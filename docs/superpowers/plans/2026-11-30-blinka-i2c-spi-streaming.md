# Blinka u2if Streamed Writes (SPI, then optional I2C) Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Make Blinka send SPI writes larger than 192 bytes over the u2if USB serial (CDC) data channel instead of 64-byte HID chunks, so large transfers such as display frames are faster. I2C gets the same treatment later only if measurement shows it's worth it (Phase 6).

**Architecture:**

- The firmware has supported `I2Cn_WRITE_FROM_UART` and `SPIn_WRITE_FROM_UART` since its first commit (2021-03-20).
- This repo's own Python library (`source/machine/i2c.py`, `source/machine/spi.py`) already uses them.
- Blinka gains a streamed path in `spi_write` for writes over 192 bytes, falling back to HID automatically when the serial port isn't usable. `_i2c_write` is left alone until Phase 6.
- Later phases add automatic recovery after a failed streamed write, move NeoPixel onto the shared helpers, and harden the firmware's stream handling.

**Tech Stack:** Python 3, hidapi, pyserial (optional at runtime), pytest; C++ / Pico SDK for Phase 4 only.

**Independence:** This plan doesn't depend on, or touch, the UART plan (`2026-11-29-blinka-uart.md`), the debug-log plan (`2026-11-30-debug-log-cdc.md`) or the Pico 2 plan (`2026-11-30-rp2350-pico2-port.md`).

## Phases

Each phase ships on its own and leaves everything working.

| Phase                                    | Repo            | Firmware change?                                 | Delivers                                                                                          | Depends on                       |
| ---------------------------------------- | --------------- | ------------------------------------------------ | ------------------------------------------------------------------------------------------------- | -------------------------------- |
| **1. Streamed SPI writes**               | Adafruit_Blinka | **No**: works with every u2if release since 2021 | Large SPI writes over CDC, HID fallback                                                           | —                                |
| 2. Reboot recovery after a failed stream | Adafruit_Blinka | No                                               | A failed streamed write reboots the u2if and restores I2C/SPI setup, so the program keeps running | Phase 1                          |
| 3. NeoPixel on the shared helpers        | Adafruit_Blinka | No                                               | One serial-port opener; NeoPixel gets the same failed-write recovery                              | Phases 1 and 2                   |
| 4. Firmware stream hardening             | adafruit/u2if   | Yes                                              | Half-sent streams can be cancelled without a reboot and can't consume another interface's bytes   | — (can run in parallel with 1–3) |
| 5. Lighter recovery in Blinka            | Adafruit_Blinka | Uses Phase 4                                     | Re-init only the failed interface on fixed firmware instead of rebooting                          | Phases 2 and 4                   |
| 6. Streamed I2C writes (**optional**)    | Adafruit_Blinka | No                                               | Large I2C writes over CDC. Only if a real-device measurement shows a worthwhile gain              | Phase 1 (Phase 2 recommended)    |

**Phase 1 is the minimum.** It covers only what is needed to stream SPI writes on existing firmware.

- **SPI only.** SPI gains 21–28× on large writes with firmware built on pico-sdk 2.2.0, and about 8–9× with the current release UF2 (see "Firmware matters" below). It can be verified on a bare board. I2C's gain is estimated at about 1.4× at Blinka's default 100 kHz. It also brings I2C-specific failure handling, and verifying it needs a real device. So I2C is Phase 6, and optional.
- **A failed streamed write is not recovered in Phase 1.** It raises, the same as a failed NeoPixel write does today. The firmware is then stuck waiting for the missing bytes, and it can swallow later streamed data, even on another interface. Restarting the program fixes it, because Blinka resets the u2if when it connects.
- **Phase 2 adds automatic recovery.** It reboots the device mid-session and re-sends the I2C/SPI setup. Nothing in Blinka does that today (the only reset is in `open()`), so it's a separate PR that can be reviewed on its own.

## Measured speed-up: SPI over HID vs serial (2026-12-01)

**Setup:**

- Raspberry Pi Pico (RP2040) running u2if firmware built with pico-sdk 2.2.0 (`feature/pico-sdk-2.2.0`). Nothing was attached to SPI0, which doesn't affect write timing.
- macOS host, Python 3.11, hidapi and pyserial.
- Measured with this repo's `source/machine` library, which has both paths:
  - `SPI._spi_write_direct` is the HID path. It sends up to 61 payload bytes per 64-byte report and waits for the response each time, the same chunking as Blinka's `spi_write` today.
  - `SPI._spi_write_stream` is the CDC path Phase 1 adds to Blinka: announce over HID, send the bytes over serial, wait for the completion report.
- Each value is the median of 3 runs. "Wire limit" is the time to clock the bytes out at that SPI rate (bytes × 8 / baud), the fastest any path could go.

**SPI0 at 24 MHz** (a typical display clock):

|                          Bytes |   HID only |   Serial | Speed-up | Wire limit |
| -----------------------------: | ---------: | -------: | -------: | ---------: |
|                            256 |    10.4 ms |   3.0 ms |     3.4× |     0.1 ms |
|                          1,024 |    36.6 ms |   4.0 ms |     9.2× |     0.3 ms |
|                          8,000 |   292.8 ms |  13.7 ms |    21.3× |     2.7 ms |
|                         32,768 | 1,273.5 ms |  47.9 ms |    26.6× |    10.9 ms |
| 115,200 (240×240 RGB565 frame) | 4,203.4 ms | 148.0 ms |    28.4× |    38.4 ms |

**SPI0 at 1 MHz:**

|   Bytes |   HID only |     Serial | Speed-up | Wire limit |
| ------: | ---------: | ---------: | -------: | ---------: |
|     256 |    10.8 ms |     6.4 ms |     1.7× |     2.0 ms |
|   1,024 |    35.4 ms |    13.5 ms |     2.6× |     8.2 ms |
|   8,000 |   280.0 ms |    81.0 ms |     3.5× |    64.0 ms |
|  32,768 | 1,119.2 ms |   320.1 ms |     3.5× |   262.1 ms |
| 115,200 | 4,156.6 ms | 1,116.7 ms |     3.7× |   921.6 ms |

**What limits each path:**

- **HID is capped at about 27 KB/s, whatever the SPI clock.** Each 61-byte chunk costs one USB round trip, about 2.2 ms. A full 240×240 frame takes over 4 s, about 0.24 frames/s.
- **Serial reaches about 780 KB/s at 24 MHz** on the SDK 2.2.0 build. That's close to what USB full speed delivers in practice. A full frame takes 0.15 s, about 6.8 frames/s. The current release UF2 manages only about 250 KB/s; see "Firmware matters" below.
- **At 1 MHz, the SPI clock is the limit.** Serial gets within about 20% of the wire time, and HID is still capped at 27 KB/s.
- **Small writes gain least.** At 256 bytes the fixed cost of the announce and completion round trips dominates. Writes of 192 bytes or less stay on HID.
- **I2C wasn't measured.** A bare board can't complete an I2C write: there's no device to acknowledge the address. Phase 6 has estimates, and measuring with a real device is its first task.

**Script** (run from the u2if repo root with `PYTHONPATH=source`):

```python
import time, statistics
from machine import SPI

spi = SPI(spi_index=0)

def t(fn, buf, n=3):
    r = []
    for _ in range(n):
        s = time.perf_counter(); fn(buf); r.append(time.perf_counter() - s)
    return statistics.median(r)

for baud in (24_000_000, 1_000_000):
    spi.init(baudrate=baud)
    print(f"SPI0 @ {baud/1e6:g} MHz")
    for size in (256, 1024, 8000, 32768, 115200):
        buf = bytes(i & 0xFF for i in range(size))
        h = t(spi._spi_write_direct, buf); s = t(spi._spi_write_stream, buf)
        print(f"{size:>8} HID {h*1000:8.1f} ms  serial {s*1000:7.1f} ms  {h/s:5.1f}x"
              f"  wire {size*8/baud*1000:7.1f} ms")
spi.deinit()
```

The `source/machine` library imports the `hid` package (`hid.Device`), while Blinka uses `hidapi` (`hid.device()`). To run this script in a Blinka venv, put an adapter module named `hid` ahead of it on `PYTHONPATH`.

### Firmware matters: release 0.6.0 UF2 vs SDK 2.2.0 build (2026-12-01)

The streamed path is about 3× faster on firmware built with pico-sdk 2.2.0 than on the current release UF2 (`firmware/release/u2if_pico_v0.6.0.uf2`, pico-sdk 1.1.0). HID is unchanged.

**Setup:**

- One Raspberry Pi Pico (RP2040) on a Pimoroni Pico Explorer Base, with its 240×240 ST7789 on SPI0 (SCK GP18, MOSI GP19, CS GP17, DC GP16). The same board, cable, USB-C multiport adapter and USB 2.0 hub were used for both runs; only the firmware was changed.
- Each write was addressed to the display as a centred rectangle of the given size, with a new colour every frame. Only the pixel data was timed, not the window commands. Median of 3.
- **The panel stayed blank in these two runs** because the test held CS low for the whole run. A follow-up test isolated it: the short ST7789 start-up with CS raised after every command and frame displayed correctly, while Pimoroni's full start-up with CS held low showed nothing, even before SPI was set up a second time. With CS raised after each command, the SDK 2.2.0 build displayed every frame, each in a new colour, with the same timings (152.2 ms vs 154.3 ms for a full frame at 24 MHz; 1,116.4 ms vs 1,117.1 ms at 1 MHz). So the panel setup doesn't affect write time. The release firmware wasn't re-run with the working setup.
- Script: `st7789_bench.py` (same sizes and paths as the script above, plus the panel setup). The bare-board script above, run on the release firmware with the LCD deselected, gave the same numbers (462 ms for 115,200 bytes at 24 MHz), so the display doesn't change the timing.

**SPI0 at 24 MHz:**

|   Bytes | HID, release | Serial, release | Serial vs HID, release | HID, SDK 2.2.0 | Serial, SDK 2.2.0 | Serial vs HID, SDK 2.2.0 |
| ------: | -----------: | --------------: | ---------------------: | -------------: | ----------------: | -----------------------: |
|     256 |      10.2 ms |          4.0 ms |                   2.5× |        10.0 ms |            3.0 ms |                     3.4× |
|   1,024 |      36.0 ms |          8.0 ms |                   4.5× |        39.0 ms |            4.0 ms |                     9.8× |
|   8,000 |     276.0 ms |         34.3 ms |                   8.1× |       290.1 ms |           14.1 ms |                    20.6× |
|  32,768 |   1,147.1 ms |        129.2 ms |                   8.9× |     1,161.1 ms |           45.2 ms |                    25.7× |
| 115,200 |   4,081.0 ms |        461.2 ms |                   8.8× |     4,018.0 ms |          154.3 ms |                    26.0× |

**SPI0 at 1 MHz:**

|   Bytes | HID, release | Serial, release | Serial vs HID, release | HID, SDK 2.2.0 | Serial, SDK 2.2.0 | Serial vs HID, SDK 2.2.0 |
| ------: | -----------: | --------------: | ---------------------: | -------------: | ----------------: | -----------------------: |
|     256 |      10.4 ms |          6.0 ms |                   1.7× |        11.0 ms |            6.2 ms |                     1.8× |
|   1,024 |      34.0 ms |         16.7 ms |                   2.0× |        34.8 ms |           13.1 ms |                     2.7× |
|   8,000 |     285.0 ms |        102.3 ms |                   2.8× |       281.0 ms |           81.3 ms |                     3.5× |
|  32,768 |   1,145.0 ms |        407.4 ms |                   2.8× |     1,133.1 ms |          320.3 ms |                     3.5× |
| 115,200 |   3,996.0 ms |      1,438.8 ms |                   2.8× |     3,956.4 ms |        1,117.1 ms |                     3.5× |

**What this means for the plan:**

- **Phase 1 still pays off on the release firmware:** about 9× for a full 240×240 frame at 24 MHz (4.1 s down to 0.46 s). Blinka users who haven't reflashed get that.
- **The SDK 2.2.0 firmware triples it.** Serial goes from about 250 KB/s to about 750 KB/s. HID times don't change, so the gain is in the firmware's USB serial (CDC) handling. The newer TinyUSB in SDK 2.2.0 is the likely cause, but that hasn't been confirmed.
- **The SDK 2.2.0 build's numbers match across two Picos and two USB paths** (148 ms on the earlier bare Pico, 154 ms here), so the USB adapter and hub aren't a factor.
- **Quote the firmware with every number.** Task 1.5 and the Phase 1 PR description must say which firmware the timings were taken on.

---

## Background facts (verified 2026-11-30)

**Blinka today** (`src/adafruit_blinka/microcontroller/rp2040_u2if/rp2040_u2if.py`):

- `_i2c_write` sends every write as `| I2Cn_WRITE | ADDR | STOP | REMAIN[4] | ≤57 payload bytes |` HID reports, one round trip per chunk.
- `spi_write` sends `| SPIn_WRITE | N | ≤61 payload bytes |`, one round trip per chunk.
- The constants `I2C0_WRITE_FROM_UART = 0x84` (I2C1 `0x94`) and `SPI0_WRITE_FROM_UART = 0x64` (SPI1 `0x74`) are defined but unused.
- `neopixel_write` opens the CDC port lazily, when `self._serial is None`: it takes the first `serial.tools.list_ports.comports()` entry whose VID/PID matches the HID device. It then sleeps 0.1 s and reads HID until the completion report arrives.
- `_reset()` sends `SYS_RESET` and reopens HID only.
- `pyserial` is **not** a Blinka dependency (not in `setup.py` or `requirements.txt`). Users who never used NeoPixels may not have it, and on Linux may lack permission to open `/dev/ttyACM*`.

**Firmware protocol** (`firmware/source/interfaces/I2cMaster.cpp`, `SpiMaster.cpp`):

```
I2Cn_WRITE_FROM_UART  0x84 / 0x94
  request : | ID | ADDR | NB_BYTES[4] LE |
  immediate response: | ID | OK |
  then the host writes NB_BYTES to the CDC port
  completion response (sent later from task()): | ID | OK or NOK |
  Always ends with a STOP. One I2C transaction; chunk boundaries use no-stop/no-restart.

SPIn_WRITE_FROM_UART  0x64 / 0x74
  request : | ID | NB_BYTES[4] LE |
  immediate response, CDC bytes, completion response: as above
```

**Buffering:**

- The firmware never holds a whole frame for I2C/SPI.
- Each main-loop pass copies up to 1,216 bytes from TinyUSB's 2,432-byte CDC receive buffer into a 1,216-byte stream buffer and writes it to the bus.
- USB flow control (NAK) holds the host back when the buffer is full, so large writes can't overrun it.

Details that matter:

- **Two HID responses per streamed write**, both with the same report ID: the immediate `OK`, then the completion. The host must read until it sees the second one.
- **The firmware stays in "waiting for N bytes" until they arrive.**
  - I2C/SPI `INIT` and `DEINIT` don't clear `_totalRemainingBytesToSend`.
  - If the host announces a stream and then fails to send the bytes, only `SYS_RESET` (or sending the bytes) recovers.
  - A new stream on the _same_ bus also recovers, because `writeFromUart` overwrites the count.
  - So **open the serial port before sending the announcement.**
- **All streams share one CDC receive buffer.** The main loop calls `task()` in the order I2C0, I2C1, SPI0, SPI1, WS2812 (`main.cpp:88`). An abandoned stream on one interface therefore consumes the next stream's bytes on _another_ interface. For example, a stalled SPI0 stream sends the next NeoPixel frame out on the SPI bus.
- **NeoPixel gets stuck worse.**
  - `Ws2812b` stays in `WAIT_PIXELS` and rejects every later `WS2812B_WRITE` with error `0x02` ("transfer already in progress").
  - `WS2812B_DEINIT`/`INIT` don't reset that state.
- **`SYS_RESET` reboots the whole device.** Every interface returns to uninitialized, and the CDC port re-enumerates. Afterwards the host must:
  - reopen serial,
  - re-run I2C/SPI `INIT`,
  - re-init NeoPixel.
- **Multiple-of-64 quirk:** if the CDC write length is a multiple of 64, the last bulk packet can stay pending. Both host libraries append one extra `0x00` byte in that case. The firmware ignores it: the extra byte is flushed at the start of the next streamed write (`flushStreamRx`).
- **I2C streams always end with a stop.** Blinka's `i2c_writeto` always stops, so that's fine. `writeto_then_readfrom` is unaffected.

**Threshold:** 192 bytes (3 × 64), matching this repo's library (`source/machine/i2c.py:84`, `source/machine/spi.py:54`). Below that the HID path is about as fast and has fewer moving parts.

## Non-goals (all phases)

- Streamed reads. The firmware has no read-over-CDC path; reads stay on HID.
- Choosing between multiple CDC ports on one device (that belongs to the debug-log plan).
- Replaying GPIO, PWM or ADC setup after a reboot-based recovery.
- **Thread safety.**
  - In a single thread, streams can't mix. Each streamed write blocks from the announcement until the completion report, and for I2C/SPI the firmware sends that report only after the last byte is on the bus.
  - With threads, they can mix. Blinka's u2if driver has no lock, and `busio` has no real per-bus lock either (see "Follow-up: thread safety"), so an I2C object and an SPI object in two threads can both talk to the device at once. Two announced streams then share the firmware's one CDC receive buffer, and `_hid_read_until()` can discard a report another thread is waiting for.
  - This matches the driver today: its plain HID commands aren't thread-safe either.
  - Programs have two safe options: stay single-threaded, which is the normal case, or hold their own lock around every call to a u2if they share between threads. Say so in the PR description and the docs note (Task 1.6).
  - A driver-wide lock would have to wrap every HID exchange as well as streamed writes, so it belongs in a separate change. See "Follow-up: thread safety" at the end of this plan.

---

# Phase 1: Streamed SPI writes (Blinka only, no firmware changes)

**Scope:**

- **Change:** `rp2040_u2if.py`, plus a new test file.
- **`_i2c_write` stays unchanged:** I2C writes of every size stay on HID (Phase 6).
- **NeoPixel code stays unchanged.** It already reuses `self._serial` when it is set, so it shares the port Phase 1 opens.
- **No recovery:** a failed serial write raises and leaves the firmware waiting, as NeoPixel does today. Phase 2 adds recovery.

**Risk: low.**

- **Why it's low:**
  - The firmware path has shipped since 2021 and is used by u2if's own library. It was exercised on SDK 2.2.0 from 61 B to 115 KB, including the multiple-of-64 padding and writes larger than the 1,216-byte stream buffer.
  - SPI has no ACK, so `spi_write_blocking()` can't fail mid-write.
  - USB bulk transfers are CRC-checked and retried, and flow control (NAK) prevents overrun.
  - The completion report is sent only after the last byte is on the bus, so a CS line driven over HID can't rise early.
  - Writes of 192 bytes or less, and all reads, are unchanged. There's a HID fallback.
- **What's left:** host-side edge cases that NeoPixel already has today. Two cheap mitigations are part of Phase 1:

| Risk                                                                                                                                                      | Likelihood                                 | Mitigation in Phase 1                                                |
| --------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------ | -------------------------------------------------------------------- |
| Completion never arrives (unplug or firmware crash mid-write); the driver has no HID timeouts, so it would hang                                           | Low                                        | Completion timeout: `TimeoutError` instead of a hang (Tasks 1.3–1.4) |
| Linux ModemManager writes "AT" probes into `/dev/ttyACM*`. Junk between writes is flushed at the next announcement; junk _during_ a write reaches the bus | Low, Linux only                            | udev rule in the docs note (Task 1.6)                                |
| No permission on `/dev/ttyACM*` (`dialout`)                                                                                                               | Medium, Linux                              | Already handled: one warning, then HID                               |
| Two same-type u2if boards: HID and CDC are both "first match" and could belong to different boards                                                        | Very low; Blinka already supports one u2if | None (pre-existing)                                                  |
| Serial write fails partway                                                                                                                                | Very low                                   | Raises; Phase 2 recovers                                             |

### Task 1.1: Set up the Blinka branch

Work in your fork clone (`freemansoft/Adafruit_Blinka`). No `upstream` remote is needed:

- If Adafruit's `main` has moved, sync with **Sync fork** on GitHub or `gh repo sync freemansoft/Adafruit_Blinka`, then `git pull` on `main`.

```bash
git switch main && git pull && git switch -c u2if-spi-streaming
```

```bash
python -m pip install -e . pytest pyserial hidapi
```

```bash
python -m pytest tests -q
```

Expected: existing suite passes. Record the count.

### Task 1.2: Unit tests (write first)

**Files:**

- Create: `tests/test_rp2040_u2if_streaming.py`

Follow `tests/test_busio_i2c.py`: no board detection, no hardware.

- `FakeHid`: `write(report)` records reports. `read(64, timeout_ms=0)` returns scripted responses and records `timeout_ms`; when told to go silent it returns `[]`, as hidapi does on timeout. Default script: answer each request with `| ID | 0x01 |`, and after a stream announcement, the next read after the serial write returns the completion `| ID | 0x01 |`.
- `FakeSerial`: records `write()`, `reset_output_buffer()`, `flush()` and `close()` calls. It can be told to raise on `write()`.
- Build an `RP2040_u2if` instance, set `_hid`, `_serial`, `_opened = True` directly, and patch the port finder so tests never touch real ports. Patch `_reset` to record calls instead of sleeping and reopening HID.

Cases:

1. `spi_write(bytes(192))` uses HID only: four `0x62` reports (61 + 61 + 61 + 9 bytes), no serial writes.
2. `spi_write(bytes(193))` sends one HID report `64 C1 00 00 00`, writes 193 bytes to serial, reads two `0x64` responses, and sends no `0x62` reports.
3. `spi_write(buf, start=10, end=400)` streams exactly `buf[10:400]` (390 bytes) and announces 390.
4. A 256-byte write (multiple of 64) writes 256 bytes plus one `0x00` byte, but announces 256.
5. Completion `NOK` raises `RuntimeError("SPI write error")`.
6. SPI index 1 uses `0x74`.
7. **I2C unchanged:** `_i2c_write(0x3C, bytes(1025))` sends only `0x82` HID reports and never touches serial. (Phase 6 changes this.)
8. **Fallback:** a 1000-byte SPI write uses HID chunks, sends no stream announcement, and issues a single warning (check with `pytest.warns`) in each of these cases:
   - the port finder returns nothing,
   - `import serial` raises `ImportError`,
   - opening raises `OSError`.

   A second large write doesn't warn again and doesn't try to open the port again.

9. **Failed serial write:** if `serial.write` raises after the announcement, the original exception propagates and `_reset()` is not called. (Phase 2 changes this.)
10. A stale report with another ID (for example a leftover NeoPixel `0xA2` completion) arriving first doesn't get mistaken for the immediate `OK` of a new SPI stream: the reader matches on report ID.
11. **NeoPixel shares the port:** after a streamed SPI write has opened `_serial`, `neopixel_write` uses that same object and doesn't call `comports()` again.
12. **Completion timeout:** if the completion never arrives (`FakeHid` goes silent after the serial write), `spi_write` raises `TimeoutError` and `_reset()` isn't called. (Phase 2 adds recovery here.) Patch `time.monotonic` so the test doesn't wait.
13. **Timeout scales with the write:** the completion read's deadline is `2 s + 2 × bytes × 8 / baud`:
    - 115,200 bytes after `spi_configure(100_000)` → about 20.4 s;
    - after `spi_configure(24_000_000)` → about 2.08 s;
    - if `spi_configure` was never called, it assumes 100 kHz.
14. **Announce timeout:** if the immediate response never arrives, `TimeoutError` is raised after 2 s and no serial bytes are written.

```bash
python -m pytest tests/test_rp2040_u2if_streaming.py -q
```

Expected: FAIL.

### Task 1.3: Serial helpers

**Files:**

- Modify: `src/adafruit_blinka/microcontroller/rp2040_u2if/rp2040_u2if.py`

**Step 1:** Add `import warnings` at the top of the module (`time` is already imported). Add to `__init__`:

```python
self._serial_unavailable = False
self._spi_baudrate = None   # from the last successful spi_configure; sizes the completion timeout
```

At the end of `spi_configure`, after the `INIT` response is `OK`:

```python
self._spi_baudrate = baudrate
```

**Step 2:** Add methods:

```python
STREAM_THRESHOLD = 3 * 64     # bytes; above this, writes go over CDC
STREAM_ANNOUNCE_TIMEOUT = 2.0  # s, for the immediate response
STREAM_TIMEOUT_MARGIN = 2.0    # s, added to twice the expected bus time

def _open_serial(self):
    """Open the u2if CDC data port. Returns it, or None if unusable (cached)."""
    if self._serial is not None:
        return self._serial
    if self._serial_unavailable:
        return None
    reason = "no matching serial port"
    try:
        import serial
        import serial.tools.list_ports
    except ImportError:
        reason = "pyserial is not installed"
    else:
        for port in serial.tools.list_ports.comports():
            if port.vid == self._vid and port.pid == self._pid:
                try:
                    self._serial = serial.Serial(port.device)
                    return self._serial
                except (OSError, serial.SerialException) as err:
                    reason = f"cannot open {port.device}: {err}"
                    break
    self._serial_unavailable = True
    warnings.warn(f"u2if: large writes will use HID ({reason}).")
    return None

def _serial_write(self, buf):
    self._serial.write(buf)
    if len(buf) % 64 == 0:
        self._serial.write(b"\x00")  # firmware CDC quirk, see u2if
    self._serial.flush()

def _hid_read_until(self, report_id, timeout=None):
    """Read HID reports until one with report_id arrives; skip others.

    timeout is in seconds; None waits forever, as the rest of the driver does.
    Raises TimeoutError when the deadline passes.
    """
    deadline = None if timeout is None else time.monotonic() + timeout
    while True:
        if deadline is None:
            resp = self._hid.read(64)
        else:
            remaining_ms = int((deadline - time.monotonic()) * 1000)
            if remaining_ms <= 0:
                raise TimeoutError(f"u2if: no 0x{report_id:02X} report within {timeout:.1f} s")
            resp = self._hid.read(64, remaining_ms)  # hidapi returns [] on timeout
        if resp and resp[0] == report_id:
            return resp
```

The timeout turns a hang into an exception. After a `TimeoutError` the firmware may still be mid-stream, so a late completion could be mistaken for the next streamed write's immediate response (same report ID). Phase 1 documents "restart the program after this error"; Phase 2's reboot recovery clears it.

### Task 1.4: Streamed path with fallback

**Files:**

- Modify: `src/adafruit_blinka/microcontroller/rp2040_u2if/rp2040_u2if.py`

**Step 1:** A shared private method:

```python
def _stream_write(self, cmd_id, header, payload, timeout):
    """Announce a CDC write over HID, send it, wait for completion.

    timeout (s) bounds the wait for the completion report.
    Returns None if the serial port isn't usable (nothing was sent),
    otherwise True/False for the firmware's completion status.
    """
    if self._open_serial() is None:
        return None
    self._serial.reset_output_buffer()
    self._hid.write(b"\0" + bytes([cmd_id]) + header + b"\0" * (64 - 1 - len(header)))
    if self._hid_read_until(cmd_id, self.STREAM_ANNOUNCE_TIMEOUT)[1] != self.RESP_OK:
        raise RuntimeError("u2if stream announce error")
    self._serial_write(payload)  # Phase 2 wraps this and the read below with recovery
    return self._hid_read_until(cmd_id, timeout)[1] == self.RESP_OK  # completion
```

The announcement is written directly and read with `_hid_read_until`, not `_hid_xfer`, so a stale report with another ID is skipped (Task 1.2, case 10).

**Step 2:** In `spi_write`, after computing `end` and before the HID loop:

```python
if (end - start) > self.STREAM_THRESHOLD:
    cmd = self.SPI0_WRITE_FROM_UART if self._spi_index == 0 else self.SPI1_WRITE_FROM_UART
    n = end - start
    baud = self._spi_baudrate or 100_000  # Blinka's busio default if never configured
    timeout = self.STREAM_TIMEOUT_MARGIN + 2 * n * 8 / baud  # 2x: actual clock can be below the request
    result = self._stream_write(cmd, n.to_bytes(4, "little"), bytes(buffer[start:end]), timeout)
    if result is True:
        return
    if result is False:
        raise RuntimeError("SPI write error")
    # result is None: serial port unusable, fall through to HID chunks
```

`_stream_write` takes the command header and timeout as parameters, so Phase 6 can reuse it for I2C (header `ADDR | NB_BYTES[4]`, bus time 9 bits per byte).

**Step 3:** Run the tests.

```bash
python -m pytest tests/test_rp2040_u2if_streaming.py -q
```

Expected: PASS.

```bash
python -m pytest tests -q
```

Expected: everything still passes.

### Task 1.5: Hardware verification and timing

Use a Pico with u2if firmware (any release since 2021), and `BLINKA_U2IF=1`.

**Step 0: Bare-board SPI timing (no display needed).**

- Through Blinka (`busio.SPI`, `configure(baudrate=24_000_000)`), time `spi.write()` for the sizes in "Measured speed-up" on `main` and on this branch.
- Expected: `main` matches the HID column and this branch is close to the Serial column for the firmware on the board. Blinka adds a little Python overhead per call.
- Run it on both the release UF2 and an SDK 2.2.0 build if you can. Note in the results which firmware each number came from (see "Firmware matters").

**Step 1: SPI display.**

- Use a 240×240 GC9A01 or an ST7789 through `adafruit_rgb_display`. A full-screen fill is 115,200 bytes.
- On a Pico Explorer Base, use the GP16 workaround in "Phase 1 results": its LCD's DC line is GP16, which u2if takes back as SPI0 MISO on every `configure()`. Or use a display wired to a free GPIO for DC.
- Time 20 full fills before (on `main`) and after (on this branch):

```python
import time, board, busio, digitalio
from adafruit_rgb_display import st7789  # or gc9a01a
# … set up display with your pins …
t = time.monotonic()
for i in range(20):
    display.fill(0xF800 if i % 2 else 0x001F)
print("fills/s:", 20 / (time.monotonic() - t))
```

Expected: a clear speed-up and identical picture.

**Step 2: I2C unchanged.** If you have an I2C device, run an example (e.g. a BMP280 sensor or an SSD1306 display) and confirm it behaves as on `main`. I2C writes still use HID in this phase.

**Step 3: Small SPI writes unchanged.** Run a small SPI write (≤192 bytes) and confirm it still uses HID: no serial traffic, same timing as `main`.

**Step 4: Fallback.**

- `pip uninstall pyserial`, rerun Step 1. Expected: one warning, display still works at the old speed.
- Reinstall pyserial. On Linux, remove yourself from `dialout` (or `chmod 600` the tty) and rerun. Expected: same warning-and-fallback.

**Step 5: Failed write (documents the Phase 1 limitation).**

1. Do one large SPI write.
2. Replace the port's `write` with a function that writes the first 500 bytes and then raises `serial.SerialException`, and attempt another large write. Expected: the exception reaches the caller.
3. Restart the script. Expected: everything works again, because `open()` resets the u2if.

**Step 6: NeoPixel regression.** Run a NeoPixel example. Expected: unchanged.

**Step 6a: Slow clock doesn't time out.** `configure(baudrate=100_000)` and write 115,200 bytes, which takes about 9.2 s on the wire (timeout about 20.4 s). Expected: completes, no `TimeoutError`.

**Step 7: Mixed use.** In one script, alternate NeoPixel writes, large SPI writes and I2C sensor reads for a few minutes. Expected: no hangs or "write error" exceptions.

Record the before/after numbers for the PR description.

### Phase 1 results (2026-12-02)

**Code and tests (Blinka branch `u2if-spi-streaming`, uncommitted):**

- Driver: `src/adafruit_blinka/microcontroller/rp2040_u2if/rp2040_u2if.py`.
- Tests: `tests/test_rp2040_u2if_streaming.py`, 19 tests covering all 14 cases in Task 1.2. They were written first, and 17 of them failed before the change.
- CI: the new test file is added to the hardware-free list in `.github/workflows/build.yml`.
- CI's full list: 1,619 passed (1,600 before), 4 skipped. `pre-commit run --all-files` passes.

**Hardware: Pimoroni Pico Explorer Base, SDK 2.2.0 u2if build, through `busio.SPI` at 24 MHz, median of 3:**

- The HID column forces large writes onto the unchanged HID loop, which is the same code `main` runs.
- Only the pixel-data write is timed.

|   Bytes |        HID |   Stream | Speed-up |
| ------: | ---------: | -------: | -------: |
|   1,024 |    33.9 ms |   4.0 ms |     8.5× |
|   8,000 |   290.2 ms |  13.1 ms |    22.1× |
|  32,768 | 1,110.6 ms |  46.5 ms |    23.9× |
| 115,200 | 3,929.0 ms | 153.6 ms |    25.6× |

- **Step 3:** a 192-byte write stayed on HID, with no stream announce.
- **Step 6a:** 115,200 bytes at 100 kHz took 10.99 s, with no `TimeoutError`.
- 27 frames were drawn. There were no warnings, and the port used was `/dev/cu.usbmodem1101`.
- A repeat run on 2026-12-02 was checked by eye: every frame appeared on the panel. Timings were within 4% of the table (full frame 4,059.2 ms over HID, 152.5 ms streamed, 26.6×).
**Steps 0, 4 and 5 (2026-12-02, same Pico Explorer Base, SDK 2.2.0 u2if build):**

- **Step 0, Blinka `main` (6ac1948) vs this branch.**
  - Bare `busio.SPI.write()` at 24 MHz, with the LCD deselected (CS high). Median of 3.
  - `main` was run from a detached worktree, with the same venv and board.

  |   Bytes |     `main` | This branch | Speed-up | Streamed on branch |
  | ------: | ---------: | ----------: | -------: | -----------------: |
  |     192 |     8.0 ms |      8.0 ms |     1.0× |      no (HID, 0/3) |
  |     256 |     9.9 ms |      3.0 ms |     3.3× |                3/3 |
  |   1,024 |    34.0 ms |      4.0 ms |     8.5× |                3/3 |
  |   8,000 |   287.6 ms |     13.0 ms |    22.1× |                3/3 |
  |  32,768 | 1,137.3 ms |     45.0 ms |    25.3× |                3/3 |
  | 115,200 | 4,114.7 ms |    147.2 ms |    28.0× |                3/3 |

  - `main` matches the forced-HID column in the table above.
  - At 192 bytes and below, the branch takes the same time as `main`, because it uses the same HID path.

- **Step 4, fallback without pyserial:** `pip uninstall pyserial` (3.5) in the test venv, then 3 full frames drawn to the panel.
  - There was exactly one warning: `UserWarning: u2if: large writes will use HID (pyserial is not installed).`
  - `_serial` stayed `None`, and the port was marked unavailable.
  - Each full frame took 4.02, 4.10 and 4.08 s, which is HID speed. pyserial was then reinstalled.
  - The Linux permission case (`dialout`) can't be tested on macOS. The "can't open the port" path is covered by the unit tests only.

- **Step 5, failed write:**
  1. A green full frame streamed normally, in 175 ms.
  2. The port's `write` was then replaced with one that sends 500 bytes and raises.
  3. The next full frame raised `serial.serialutil.SerialException: forced failure after 500 bytes` to the caller after 0.04 s. It didn't hang.
  4. A new process, whose `open()` resets the u2if, then streamed a blue frame and a gradient: 166 ms and 153 ms, 2 of 2 streamed, on the same port `/dev/cu.usbmodem1101`.
  - So a restart recovers, as Phase 1 documents. Recovery in the same process is Phase 2.

- **Step 1, `adafruit_rgb_display` 3.14.6 (with `adafruit_bus_device` 5.1.5), on the Pico Explorer Base:**
  - As documented: blank, in two runs.
  - With the GP16 workaround below: full-screen fills of 290–340 ms, each shown on the panel.
  - **Those fills were offset**, covering only part of the screen. The library always sets the panel to 180° (`MADCTL 0xC0`). The ST7789 has 320 rows of memory, and with that setting this 240×240 panel shows rows 80–319.
  - `y_offset=80` filled the screen, but upside down compared with Pimoroni's orientation: the library's (0, 0) was bottom-right.
  - The library's `rotation` only rotates `image()`, not shapes or pixels.
  - Sending `MADCTL 0x00` (Pimoroni's value) after start-up, with no offset, drew full screen and upright, with (0, 0) at top-left. Checked by eye with a centred square and a corner marker.
  - No before/after against `main` yet.
  - See "Pico Explorer Base + u2if" below.
- **Steps 6 and 7, NeoPixel and mixed use (committed branch `7f6b431`, 2026-12-02).** Two 90-second runs.
  - Each loop did, in order:
    1. `neopixel_write` to GP2: 16, 30 or 100 pixels, including the 64-byte multiple-of-64 case;
    2. a streamed 115,200-byte SPI frame;
    3. another `neopixel_write`;
    4. a streamed 8,000-byte SPI write;
    5. two small HID SPI writes.
  - GP2 is a free header pin with no strip attached. So this checks the USB protocol, not the LEDs. The NeoPixel code itself is unchanged.
  - In one run NeoPixel opened the serial port first; in the other, a streamed SPI write did. Both shared the same port object afterwards.

  | First to open the port | NeoPixel writes | SPI 115,200 B | SPI 8,000 B | Stream announces | Errors |
  | --- | ---: | ---: | ---: | ---: | ---: |
  | NeoPixel | 383, median 107 ms | 191, median 152.1 ms | 191, median 13.2 ms | 382 of 382 | none |
  | SPI | 384, median 107 ms | 193, median 151.8 ms | 192, median 13.2 ms | 385 of 385 | none |

  - NeoPixel time is set by `neopixel_write`'s fixed 0.1 s sleep, as on `main`.
- **On the v0.6.0 release UF2 (branch `eb307a6`, 2026-12-02).** Same Pico Explorer Base. The firmware reports version 0.6.0, and so may the SDK 2.2.0 build, so it was identified by serial throughput: about 270 KB/s, against about 780 KB/s on the 2.2.0 build.
  - **Step 0:** bare `busio.SPI.write()` at 24 MHz, median of 3.

    |   Bytes |     `main` | This branch | Speed-up |
    | ------: | ---------: | ----------: | -------: |
    |     192 |     8.0 ms |      8.0 ms |  same (HID) |
    |     256 |    10.0 ms |      4.0 ms |     2.5× |
    |   1,024 |    34.0 ms |      7.0 ms |     4.9× |
    |   8,000 |   274.0 ms |     33.0 ms |     8.3× |
    |  32,768 | 1,128.0 ms |    125.8 ms |     9.0× |
    | 115,200 | 4,022.2 ms |    431.9 ms |     9.3× |

  - **Step 5, failed write:** the exception reached the caller after 0.04 s. A restarted script streamed 2 of 2 full frames, at 443 ms and 428 ms.
  - **Step 4, no pyserial:** one warning; full frames took 4.09, 4.14 and 3.99 s over HID.
  - **Step 7, mixed use, 30 s:** 78 NeoPixel writes, plus 79 of 79 streams completed (40 full frames at a median of 452 ms, and 39 writes of 8,000 B). No errors.
  - **So Phase 1 works on the release firmware with no firmware change.** The SDK 2.2.0 build (adafruit/u2if#23) triples the gain, but isn't required.
- **Not yet run:**
  - Step 1's before/after timing on `main`.
  - Step 2 (I2C), which needs an I2C device. The I2C code is unchanged.
  - NeoPixel with a real strip.

**`adafruit_rgb_display` on the Pico Explorer Base's LCD (tested 2026-12-02).** This isn't caused by Phase 1; `main` has the same problem.

**How it was isolated.** The panel was cleared to black between runs, and each run drew a different colour, checked by eye:

| Run | Result |
| --- | --- |
| Library as documented, twice (once with 150 ms / 120 ms pauses after SWRESET / SLPOUT) | Blank |
| Library, GP16 taken back after every `configure()` with `switch_to_output(value=level)` (with and without the pauses) | Blank |
| Direct driver, unchanged | Shown |
| Direct driver, CS raised between each command and its data | Shown |
| Direct driver, SPI set up again before each transaction, with CS high | Shown |
| Direct driver, SPI set up again with CS low | Blank |
| Direct driver, GP16 re-initialised with `switch_to_output` between a command and its data | Blank |
| Library, GP16 taken back after every `configure()` and then DC set to its level again | Shown, but offset (no pauses needed) |
| Same, with `y_offset=80` | Full screen, upside down |
| Same, no offset, plus `MADCTL 0x00` after start-up | Full screen, upright |

**Two bugs, one on the Pico Explorer Base and one in Blinka:**

1. **GP16 conflict (u2if firmware + Pico Explorer Base).** Explained in the note below.
2. **`switch_to_output(value=True)` leaves the pin low on u2if (Blinka).**
   - `DigitalInOut.switch_to_output()` sets `direction`, then `value`, then `drive_mode`.
   - The `drive_mode` setter calls `Pin.init()` again.
   - On u2if that sends `GPIO_INIT_PIN`, and the firmware's `gpio_init()` does `gpio_put(pin, 0)`.
   - Confirmed by reading GP16 back: low after `switch_to_output(value=True)`, high after `value = True`.
   - That's why the first workaround failed: DC dropped low just before each data write.
   - See "Follow-up: `switch_to_output(value=True)` on u2if".

Text for the PR, and for anyone using a Pimoroni Pico Explorer Base with u2if:

> **Pico Explorer Base + u2if: why the built-in LCD stays blank with `adafruit_rgb_display`**
>
> The Pimoroni Pico Explorer Base labels GP16 "MISO" on its silkscreen, both on the back and beside the breakout connectors on the front. But the onboard ST7789 never sends anything back to the Pico, so it doesn't need MISO. Instead, the Pico Explorer Base wires GP16 to the display's **DC (data/command)** input. Pimoroni's own driver confirms this: `get_spi_pins(PICO_EXPLORER_ONBOARD)` in `common/pimoroni_bus.cpp` (pimoroni-pico) returns `cs=17, sck=18, mosi=19, miso=PIN_UNUSED, dc=16`.
>
> **What DC is.** DC is not part of SPI. It's an extra GPIO that many display controllers add next to the SPI lines: ST7789, ILI9341, GC9A01 and SSD1306 in SPI mode, among others.
> - The host drives DC **low** while it sends a command byte (for example "set column window" or "start pixel write").
> - It drives DC **high** while it sends that command's parameters or pixel data.
> - SPI itself only moves bytes. DC tells the display what the bytes mean.
> - Some controllers also have a "3-wire" mode that sends DC as a 9th bit of each word, with no DC pin. The Pico Explorer Base doesn't use that mode.
>
> **Why u2if breaks it** (tested with `adafruit_rgb_display` 3.14.6):
> - u2if's Pico firmware maps SPI0 to SCK GP18, MOSI GP19 and **MISO GP16**.
> - Every time the host sets up the SPI bus, the firmware switches all three pins to the SPI function. That includes Blinka's `busio.SPI.configure()`, which sends the u2if SPI init command.
> - In the SPI function, GP16 is MISO, an input, so it stops driving DC. The display can't tell commands from data and stays blank. The backlight still comes on.
> - `adafruit_rgb_display`, through `adafruit_bus_device.SPIDevice`, sets DC and then calls `configure()` before **every** write. So GP16 is taken away just before each byte is sent.
>
> **Workaround with `adafruit_rgb_display`:** after every `configure()`, take GP16 back as an output and set DC to the level the driver last asked for. Then set it with `value`, because on u2if `switch_to_output(value=True)` leaves the pin low (a separate Blinka bug). Also send `MADCTL 0x00` after start-up. The library otherwise sets the panel to 180°, so drawing lands 80 rows off this 240×240 panel and upside down. Tested on the panel:
>
> ```python
> import os
> os.environ["BLINKA_U2IF"] = "1"
> import board, busio, digitalio
> from adafruit_rgb_display import st7789
>
> class Gp16Dc:
>     """DC on GP16, taken back after every u2if SPI setup."""
>     def __init__(self):
>         self.pin = digitalio.DigitalInOut(board.GP16)
>         self.level = False
>     def switch_to_output(self, value=False, **kwargs):
>         self.pin.switch_to_output(**kwargs)
>         self.value = value
>     @property
>     def value(self):
>         return self.level
>     @value.setter
>     def value(self, v):
>         self.level = v
>         self.pin.value = v
>     def reclaim(self):
>         self.pin.switch_to_output()
>         self.pin.value = self.level  # switch_to_output(value=True) ends low on u2if
>
> spi = busio.SPI(board.GP18, MOSI=board.GP19)
> dc = Gp16Dc()
> _configure = spi.configure
> def configure(**kwargs):
>     _configure(**kwargs)
>     dc.reclaim()
> spi.configure = configure
>
> display = st7789.ST7789(spi, cs=digitalio.DigitalInOut(board.GP17), dc=dc,
>                         width=240, height=240, baudrate=24_000_000)
> display.write(0x36, b"\x00")  # MADCTL: Pimoroni's orientation; full screen, upright
> display.fill(0xF800)
> ```
>
> **Driving the panel yourself:**
> - Configure SPI once.
> - Then take GP16 back as an output and set DC with `value`.
> - Raise CS after each command and after each frame. The panel stayed blank when CS was held low for a whole run.
> - Don't set SPI up again while CS is low. That also blanked the panel.
>
> Breakouts in the Pico Explorer Base's slots that really use MISO on GP16 are not affected.
>
> **Proper fix (u2if firmware):** let SPI be set up write-only, so the firmware leaves the MISO pin alone. One way is a flag in the SPI init command that makes `SPIMaster::init` skip `gpio_set_function` on MISO. This is separate from the streaming work.

### Task 1.6: Lint, docs and PR

```bash
pre-commit run --all-files
```

```bash
python -m pytest tests -q
```

- Add a short note to the u2if section of Blinka's docs, or to the PR description if there's no in-repo page:
  - Large SPI writes (over 192 bytes) use the USB serial port when `pyserial` is installed and the port can be opened, otherwise HID. I2C writes are unchanged.
  - A failed streamed write raises, and the program must be restarted (as with NeoPixel today). That includes a `TimeoutError` when the completion doesn't arrive in time. Phase 2 adds automatic recovery.
  - **Linux:** stop ModemManager from probing the u2if serial port, which can inject bytes into a write. Add a udev rule, for example `/etc/udev/rules.d/56-u2if-modemmanager.rules`, then `sudo udevadm control --reload-rules && sudo udevadm trigger`:

    ```
    # Raspberry Pi Pico running u2if
    ATTRS{idVendor}=="cafe", ATTRS{idProduct}=="4005", ENV{ID_MM_DEVICE_IGNORE}="1"
    # Adafruit RP2040 boards (u2if and CircuitPython both expose a CDC port)
    ATTRS{idVendor}=="239a", ENV{ID_MM_DEVICE_IGNORE}="1"
    ```

    The u2if firmware README's Linux section covers only hidraw permissions. This rule belongs there too, as a separate small u2if docs change.

  - Like the rest of the u2if driver, streamed writes aren't thread-safe. Single-threaded programs, the normal case, need do nothing. Programs that use one u2if from several threads must hold their own lock around every call to it: I2C, SPI, NeoPixel, GPIO, PWM and ADC.

- Commit in two pieces:
  1. serial helpers,
  2. streamed SPI writes with tests.
- Push to the fork and open the PR:

```bash
git push -u origin u2if-spi-streaming
gh pr create --repo adafruit/Adafruit_Blinka --base main --head freemansoft:u2if-spi-streaming
```

Include the timing table from Task 1.5, with the firmware each column was measured on. Mention that the speed-up is about 9× on the current release UF2 and about 26× on firmware built with pico-sdk 2.2.0. If the display test was on a Pico Explorer Base, add the GP16/DC note from "Phase 1 results", so reviewers know why the test drives the panel directly instead of through `adafruit_rgb_display`.

---

# Phase 2: Reboot recovery after a failed stream (Blinka only, no firmware changes)

**Why:**

- After a failed streamed write, the firmware waits forever for the missing bytes.
- All streams share one CDC receive buffer, so the stuck stream can swallow the next streamed write's bytes, even on another interface.
- On existing firmware, `SYS_RESET` is the only way out. The reboot drops all interface state, so the host has to put back what it knows about.

**New behaviour:** nothing in Blinka recovers mid-session today. MCP2221 retries and uses that chip's own I2C cancel command; u2if has no cancel until Phase 4. Keeping this in its own PR lets it be reviewed on its own.

**Branch:** stacked on Phase 1, or from `main` once Phase 1 is merged:

```bash
git switch -c u2if-stream-recovery u2if-spi-streaming
```

### Task 2.1: Tests (write first)

Add to `tests/test_rp2040_u2if_streaming.py`, replacing Phase 1's cases 9 and 12:

1. **Failed serial write or completion timeout:** if `serial.write` raises after the announcement, or the completion read raises `TimeoutError`, `_recover_failed_stream()` runs and the original exception is re-raised.
2. **State after recovery:** after `_recover_failed_stream()`:
   - The old serial handle was closed, and `_serial` is `None`.
   - `_neopixel_initialized` is `False`, because the reboot drops the NeoPixel setup.
   - `_reset()` was called once.
   - The last `i2c_configure(baudrate, pullup)` and `spi_configure(baudrate)` were re-sent as `INIT` reports, in that order.
   - Nothing is replayed for a bus that was never configured.
3. A failure inside `_recover_failed_stream()` (for example `_reset()` raising `OSError` because the device was unplugged) propagates, and the original exception is chained as its context.

```bash
python -m pytest tests/test_rp2040_u2if_streaming.py -q
```

Expected: FAIL.

### Task 2.2: Remember the bus setup

**Files:**

- Modify: `src/adafruit_blinka/microcontroller/rp2040_u2if/rp2040_u2if.py`

Phase 1 already records `_spi_baudrate`. Add the I2C equivalent.

**Step 1:** Add to `__init__`:

```python
self._i2c_config = None   # (baudrate, pullup) from the last successful i2c_configure
```

**Step 2:** At the end of `i2c_configure`, after the `INIT` response is `OK`:

```python
self._i2c_config = (baudrate, pullup)
```

### Task 2.3: Recover and restore

**Step 1:** Add:

```python
def _recover_failed_stream(self):
    """Reboot the firmware out of a half-sent CDC stream and restore host state."""
    if self._serial is not None:
        try:
            self._serial.close()
        except Exception:  # port may already be gone
            pass
    self._serial = None                 # CDC re-enumerates after the reboot
    self._neopixel_initialized = False  # reboot drops the WS2812 setup
    self._reset()                       # SYS_RESET, reopen HID
    if self._i2c_config is not None:
        self.i2c_configure(*self._i2c_config)
    if self._spi_baudrate is not None:
        self.spi_configure(self._spi_baudrate)
```

**Step 2:** In `_stream_write`, wrap the serial write and the completion read:

```python
try:
    self._serial_write(payload)
    ok = self._hid_read_until(cmd_id, timeout)[1] == self.RESP_OK  # completion
except Exception:  # includes TimeoutError
    self._recover_failed_stream()  # firmware may still be waiting for bytes, or mid-stream
    raise
return ok
```

GPIO, PWM and ADC setup is also lost by the reboot and is not replayed. Say so in the PR. Phase 5 avoids the reboot on fixed firmware.

**Step 3:** Run the tests.

```bash
python -m pytest tests -q
```

Expected: PASS.

### Task 2.4: Hardware: forced failure

In one script:

1. Set up SPI and I2C. A bare board is enough: SPI writes need nothing attached, and an I2C scan with pull-ups returns an empty list.
2. Do one large SPI write.
3. Replace the port's `write` with a function that writes the first 500 bytes and then raises `serial.SerialException`.
4. Attempt a large write (expect the exception).
5. Restore normal behaviour.
6. Do another large SPI write and an I2C scan.

Expected: the device reboots once. Both operations then work without re-creating the `busio` objects.

Also rerun the Phase 1 hardware steps to check nothing changed on the success path.

### Task 2.5: Lint, docs and PR

- Run `pre-commit run --all-files` and `python -m pytest tests -q`.
- Update the docs note from Task 1.6: a failed streamed write now reboots the u2if and restores I2C/SPI, but not GPIO, PWM or ADC setup.
- Push and open a PR to `adafruit/Adafruit_Blinka`. If Phase 1 isn't merged yet, say the PR is stacked on it.

---

# Phase 3: NeoPixel on the shared helpers (Blinka only, no firmware changes)

**Why:**

- `neopixel_write` still has its own port-opening code.
- If its serial write fails partway, the firmware stays stuck in `WAIT_PIXELS`, and every later NeoPixel write fails with "transfer already in progress" until the process restarts.

Phase 3 moves NeoPixel onto the Phase 1 helpers and gives it the Phase 2 recovery. Do it on a new branch from `main` once Phases 1 and 2 are merged, or stacked on the Phase 2 branch if the maintainers prefer.

### Task 3.1: Tests (write first)

Add to `tests/test_rp2040_u2if_streaming.py`:

1. `neopixel_write` opens the port through `_open_serial()`. When it returns `None`, it raises `RuntimeError("Could not find Pico com port.")`, the same message as today.
2. **NeoPixel recovery:** if `serial.write` raises during `neopixel_write`, `_recover_failed_stream()` runs and the error is re-raised. The next `neopixel_write` sends `WS2812B_DEINIT`/`INIT` again.
3. A 256-pixel-byte frame (multiple of 64) still gets the extra `0x00` byte.

Expected: FAIL.

### Task 3.2: Refactor `neopixel_write`

- Use `_open_serial()` and raise the existing `RuntimeError` when it returns `None`.
  - Note: `_open_serial()` sets `_serial_unavailable` and warns once. That's fine for NeoPixel, because it raises anyway.
- Send pixels with `_serial_write()`, wrapped:

  ```python
  try:
      self._serial_write(buf)
  except Exception:
      self._recover_failed_stream()  # firmware is stuck in WAIT_PIXELS otherwise
      raise
  ```

- Read the completion with `_hid_read_until(self.WS2812B_WRITE)`.
- Keep the existing `time.sleep(0.1)`; removing it is a separate behaviour change.

### Task 3.3: Verify and PR

- Run `python -m pytest tests -q` and `pre-commit run --all-files`.
- Hardware:
  - Run a NeoPixel example.
  - Run the Task 2.4 forced-failure test, but on a NeoPixel write. Expected: the next NeoPixel write works.
- Open a PR to `adafruit/Adafruit_Blinka`.

---

# Phase 4: Firmware stream hardening (adafruit/u2if)

**Goal:** a half-sent stream on one interface can be cancelled without rebooting the device, and can never consume another interface's bytes. This phase is independent of Phases 1–3 and can be done in parallel. It's also independent of the UART, debug-log and Pico 2 plans.

**Files:** `firmware/source/interfaces/StreamedInterface.h/.cpp`, `I2cMaster.cpp`, `SpiMaster.cpp`, `Ws2812b.cpp`; also `I2s.cpp` and `Hub75.cpp` if they follow the same pattern.

**Branch:** in this repo:

```bash
git switch -c feature/stream-hardening feature/pico-sdk-2.2.0   # main once the SDK 2.2 upgrade is merged
```

### Task 4.1: Cancel helper in `StreamedInterface`

Add `void cancelStream()`, which:

- sets `_totalRemainingBytesToSend = 0`,
- sets both buffers' size to 0,
- flushes the CDC receive buffer (`flushStreamRx()`), but **only if this interface owns the active stream** (Task 4.2). That way, cancelling one interface never discards bytes that belong to another interface's live stream.

### Task 4.2: One stream owner at a time

- Add a `static StreamedInterface* _activeStream` to `StreamedInterface`.
- Every stream start (`I2CMaster::writeFromUart`, `SPIMaster::writeFromUart`, `Ws2812b::write`) does three things:
  - calls `cancelStream()` on the previous owner if it is a different interface (ending its abandoned stream),
  - sets `_activeStream = this`,
  - flushes the CDC receive buffer.
- Each `task()` reads CDC data only when `_activeStream == this`.
- `_activeStream` is cleared when a stream completes or is cancelled.

This removes the cross-interface theft described in "Details that matter".

### Task 4.3: WS2812 stuck state

- In `Ws2812b::deinit()`, call `cancelStream()` and set `_internalState = INTERNAL_STATE::IDLE`, _before_ the existing early return for `NOT_INITIALIZED`. That way, a `DEINIT` always unsticks the state machine.
- Do the same at the start of `Ws2812b::init()`.
- If the state was `WAIT_PIXELS`, the host never got the completion report and won't get one; do not send one now.
- If it was `TRANSFER_IN_PROGRESS`, the acknowledgement was already sent, and the existing DMA abort handles the rest.

### Task 4.4: I2C/SPI

- Call `cancelStream()` in `I2CMaster`/`SPIMaster` `init()` and `deinit()`.
- For I2C, also clear `_currentStreamAddress` and set `_i2cInst->restart_on_next = 1`, matching what the completion path does.

### Task 4.5: Version and protocol docs

- Bump the firmware minor version (coordinate with the UART plan's 0.7.0).
- Document in `PicoInterfacesBoard.h` that `DEINIT` of a streamed interface cancels a pending stream.

### Task 4.6: Verify on hardware

Use a Pico with the `source/machine` library or a short `hid` script:

| Scenario                                                                                          | Expected after fix                                            |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| Announce `WS2812B_WRITE` for 400 bytes, send 100, then `WS2812B_DEINIT`, `INIT`, and a full write | Frame shows; no `0x02` error                                  |
| Announce `SPI0_WRITE_FROM_UART` for 1000 bytes, send 100, then a full NeoPixel write              | Pixels correct; nothing extra on the SPI bus (logic analyzer) |
| Announce `I2C0_WRITE_FROM_UART`, send part, then `I2C0_DEINIT`/`INIT` and a sensor read           | Read works without `SYS_RESET`                                |
| Normal large I2C, SPI and NeoPixel writes, interleaved                                            | Unchanged                                                     |
| Blinka with Phases 1–3 (unchanged) on the new firmware                                            | All their hardware steps still pass                           |

Open a PR to `adafruit/u2if` from the fork.

---

# Phase 5: Lighter recovery in Blinka (needs Phase 4 firmware)

### Task 5.1: Detect fixed firmware

- Read the firmware version once at `open()` with `SYS_GET_VN` (`| SYS_GET_VN | OK | MAJOR | MINOR | PATCH |`).
- Blinka doesn't define this command yet: add `SYS_GET_VN = 0x12` next to `SYS_RESET = 0x10`.
- Store the version, then add the constant for the first fixed version from Task 4.5.

### Task 5.2: Re-init only the failed interface

- Pass the failing interface to `_recover_failed_stream()`: `"spi"`, `"neopixel"`, or `"i2c"` if Phase 6 is done.
- On firmware at or above the fixed version, send that interface's `DEINIT` then `INIT`, using `_i2c_config`/`_spi_baudrate`. For NeoPixel, clear `_neopixel_initialized` so the next write re-inits.
- Do not reboot, and keep the serial port open.
- On older firmware, keep the Phase 2 reboot path.

### Task 5.3: Tests and PR

- Unit tests:
  - version ≥ fixed → `DEINIT`/`INIT` for that interface only, no `_reset()`, serial not closed;
  - version < fixed → Phase 2 behaviour.
- Hardware: rerun the Task 2.4 forced-failure test on Phase 4 firmware. Expected: no USB re-enumeration, and GPIO/PWM setup survives.
- Open a PR to `adafruit/Adafruit_Blinka`.

---

# Phase 6 (optional): Streamed I2C writes (Blinka only, no firmware changes)

**Do this only if Task 6.1 shows a worthwhile gain.** If it doesn't, record the numbers in the u2if docs or an issue and stop.

**Why it's separate:**

- **Modest gain.** The I2C bus itself is the bottleneck. Streaming removes only the USB share of the time. Estimates for an SSD1306 128×64 `show()` (1,025 bytes):
  - Basis: measured HID round trip of about 2.2 ms per 57-byte chunk (18 chunks), plus bus time.
  - The firmware writes each HID chunk to the bus before replying, so USB and bus time add up.
  - The streamed path pays about 3 ms of fixed cost plus the bus time.

  | I2C clock                            | Bus time | HID today | Streamed | Speed-up |
  | ------------------------------------ | -------: | --------: | -------: | -------: |
  | 100 kHz (Blinka `busio.I2C` default) |   ~92 ms |   ~134 ms |   ~95 ms |    ~1.4× |
  | 400 kHz                              |   ~23 ms |    ~63 ms |   ~26 ms |    ~2.4× |
  | 1 MHz (Fast-mode Plus)               |    ~9 ms |    ~49 ms |   ~12 ms |      ~4× |

- **Few users benefit.** Sensor writes are a few bytes and never cross the 192-byte threshold. The main beneficiaries are I2C OLEDs: 1,025 bytes for 128×64, 513 for 128×32.
- **I2C-specific failure handling.** A NACK (wrong address, missing device, loose wire) is common on I2C, but SPI writes never fail that way.
  - When an I2C stream fails, the firmware sends `NOK` and stops reading CDC. The bytes the host hasn't sent yet back up.
  - The firmware's CDC receive FIFO (2,432 bytes) plus the chunk it already took (up to 1,216) absorb about 3.6 KB.
  - For a larger write, `serial.write()` can block forever, because pyserial has no write timeout by default. The host then never reads the `NOK`.
  - Leftover bytes are harmless: the next streamed write's announcement flushes them (`flushStreamRx`).
- **Needs a real device to verify.** A bare board can't complete an I2C write.

**Branch:** from `main` once Phase 1 is merged. Phase 2 is recommended first, so a failed I2C stream also recovers automatically.

```bash
git switch main && git pull && git switch -c u2if-i2c-streaming
```

### Task 6.1: Measure first (go/no-go)

- Hardware: an SSD1306 128×64 over I2C (or another device that takes large writes).
- With `busio.I2C` at 100 kHz and at 400 kHz, time 50 `show()` calls:
  1. on `main` (HID),
  2. with a throwaway patch that streams `_i2c_write` through `_stream_write`.
- **Go** if the gain is clear at 400 kHz (around 2× or better) and noticeable at 100 kHz. Otherwise stop here and record the numbers.

### Task 6.2: Tests (write first)

Add to `tests/test_rp2040_u2if_streaming.py`:

1. `_i2c_write(0x3C, bytes(192))` uses HID only: four `0x82` reports, no serial writes.
2. `_i2c_write(0x3C, bytes(193))` sends one HID report `84 3C C1 00 00 00`, writes 193 bytes to serial, reads two `0x84` responses, and sends no `0x82` reports.
3. `_i2c_write` with `start=10, end=400` streams exactly `buffer[10:400]` (390 bytes) and announces 390.
4. I2C index 1 uses `0x94`.
5. Completion `NOK` (NACK) raises `RuntimeError("I2C write error")`. It doesn't call `_reset()`: a NACK is a normal completion, not a broken stream.
6. `stop=False` writes stay on HID whatever their size, because streamed I2C writes always end with a stop.
7. **Size cap:** a write larger than `I2C_STREAM_MAX` (Task 6.3) stays on HID.

Remove Phase 1's case 7 ("I2C unchanged"), which these replace.

### Task 6.3: Streamed path

- In `_i2c_write`, after computing `end`, add a block like Phase 1's SPI block:
  - Condition: `stop and STREAM_THRESHOLD < (end - start) <= I2C_STREAM_MAX`.
  - Command: `I2Cn_WRITE_FROM_UART`.
  - Header: `bytes([address]) + n.to_bytes(4, "little")`.
  - Error: `RuntimeError("I2C write error")`.
- `I2C_STREAM_MAX = 2432` (the firmware's CDC receive FIFO). After a NACK, the whole write still fits in the firmware's buffers, so `serial.write()` can't block. Larger I2C writes are rare and stay on HID.
  - An alternative is to open the port with a `write_timeout`. That affects SPI and NeoPixel too, so it's a separate decision; prefer the cap.

### Task 6.4: Hardware verification

- Repeat Task 6.1 on the branch. Record the before/after table for the PR.
- **NACK:** stream a 1,025-byte write to an address with no device. Expected: `RuntimeError("I2C write error")` promptly, no hang. The next large SPI write and the next I2C write both work.
- **Small writes unchanged:** run an I2C sensor example (e.g. BMP280) and confirm readings are the same.
- **Mixed use:** alternate OLED `show()`, large SPI writes and NeoPixel writes for a few minutes. Expected: no hangs or corruption.

### Task 6.5: Lint, docs and PR

- Run `pre-commit run --all-files` and `python -m pytest tests -q`.
- Update the docs note: large I2C writes (193–2,432 bytes, ending with a stop) now also use the serial port.
- Push and open a PR to `adafruit/Adafruit_Blinka` with the Task 6.1/6.4 timing table.

---

# Follow-up: thread safety (separate PR, not part of this plan's phases)

**Checked 2026-12-02** against Blinka `main` (6ac1948). It applies to the u2if driver and the MCP2221 driver alike.

**What Blinka assumes today:** a single-threaded program. Nothing in the drivers or docs promises thread safety.

- **Python isn't single-threaded.**
  - `threading` gives real threads.
  - The GIL only stops two threads running Python bytecode at the same moment. Python can switch threads between any two bytecodes, and it lets other threads run while one waits on a USB read or write.
  - Every u2if or MCP2221 command is a HID write followed by a HID read, so another thread can get in between them.
- **Neither driver has a lock.**
  - `rp2040_u2if._hid_xfer` and `mcp2221._hid_xfer` write a report, then read one back.
  - If thread A writes, then thread B writes, A can read B's reply.
- **`busio`'s locks are not thread locks.**
  - `Lockable.try_lock()` (`src/adafruit_blinka/__init__.py`) is a plain flag, checked and then set. That's CircuitPython's API, and CircuitPython has no threads, so it's for cooperating code rather than thread safety. Two threads can both get `True`.
  - `busio.I2C` creates a `threading.RLock`, but only `with i2c:` uses it, and `__exit__` also calls `deinit()`. `busio.SPI` has no lock.
- **Locking each bus wouldn't be enough.** I2C, SPI, NeoPixel, GPIO, PWM and ADC all go through one HID handle per device. An I2C call in one thread and a GPIO call in another still collide.
- **What streaming changes:**
  - In a single thread, nothing.
  - With threads, there's one new way to fail. `_hid_read_until` skips reports that don't match its command ID, so it can discard a reply another thread is waiting for. Before this change, that thread would get the wrong reply instead. Both are failures.
  - Two announced streams in different threads would also share the firmware's one CDC receive buffer (see "Background facts").

**Until this is fixed,** programs have two safe options. The Phase 1 docs note (Task 1.6) gives both.

- **Stay single-threaded.** This is the default, and how Blinka's examples and CircuitPython code are written. Nothing extra is needed.
- **Hold your own lock.** Programs that use one u2if or MCP2221 from several threads must hold one shared lock per device around every I2C, SPI, NeoPixel, GPIO, PWM and ADC call.

**Proposed fix:**

- One `threading.RLock` per device object, in `rp2040_u2if` and in `mcp2221`.
- Hold it around each complete transaction:
  - each HID write-then-read in `_hid_xfer`;
  - each multi-report operation, such as chunked I2C/SPI writes and reads, and I2C write-then-read;
  - for a stream, the whole announce, serial write and completion, so `_hid_read_until` never sees another thread's reply;
  - `neopixel_write` from its first HID command to its completion;
  - Phase 2's reset-and-restore.
- It has to be an `RLock` because these operations call `_hid_xfer` while holding the lock.
- **Cost:** one uncontended lock per HID round trip, about 0.1 µs against a round trip of about 2 ms. Effectively free.
- **Tests:**
  - Two threads hammering I2C and SPI on a fake HID device that answers out of order if two commands overlap. This must fail without the lock and pass with it.
  - The same on hardware for a few minutes, with an I2C sensor, large SPI writes and NeoPixel.
- **PR:** one PR to `adafruit/Adafruit_Blinka` covering both drivers. It is independent of the streaming phases and can land before or after them. If it lands first, rebase the streaming branch so the stream code holds the lock.

---

# Follow-up: `switch_to_output(value=True)` on u2if (separate Blinka PR)

**Found 2026-12-02** while debugging the Pico Explorer Base LCD. Not part of this plan's phases.

**Bug:** on u2if, `DigitalInOut.switch_to_output(value=True)` leaves the pin **low**.

- `switch_to_output()` in `src/digitalio.py` does these steps in order:
  1. `self.direction = Direction.OUTPUT` runs `Pin.init(OUT)` and sets the value to `False`.
  2. `self.value = value` drives the pin high.
  3. `self.drive_mode = drive_mode` runs `Pin.init(OUT)` again.
- On u2if, `Pin.init()` sends `GPIO_INIT_PIN`. The firmware's `Gpio::initPin` calls the SDK's `gpio_init()`, which does `gpio_put(gpio, 0)`. So step 3 drives the pin low again.
- **Confirmed on hardware** by reading GP16 back:
  - after `switch_to_output(value=True)`: low;
  - after `value = True`: high;
  - after `switch_to_output(value=False)`: low.
- **Impact:** code that relies on `switch_to_output(value=True)` gets a low pin. That includes chip selects set up with it and `SPIDevice`'s CS set-up. In `SPIDevice` the next transaction sets CS explicitly, so it usually goes unnoticed.
- **Other backends:** not checked. Only backends whose `Pin.init()` resets the output level are affected.

**Proposed fix:**

- In `switch_to_output()`, set `drive_mode` before `value`.
- Alternatively, make the setters skip `Pin.init()` when nothing has changed.
- Add a unit test with a fake pin whose `init()` resets the level, asserting the pin ends at the requested value.
- Hardware check: read the pin back on a u2if board.

---

# Follow-up: two USB adapters of the same kind plugged in at once (separate Blinka PR)

**Found 2026-12-03** by reading the code. Not part of this plan's phases. Covers u2if and the MCP2221.

**Update (2026-12-03, later): selection is back, but only for duplicates.** When more than one board with the USB ID being opened is plugged in, `BLINKA_U2IF_SERIAL_NUMBER` picks the board, and the reset reopen and NeoPixel port use its serial number. Without it (or with no match), Blinka raises an error listing the boards. One board of the USB ID: unchanged. Branch `u2if-single-board` at `d4838d3`, PR adafruit/Adafruit_Blinka#1168. #1167's `_open_serial()` needs the same serial-number check, in whichever PR merges second.

**Decision (2026-12-03): for u2if, fail instead of choosing.** The serial-number pairing and `BLINKA_U2IF_SERIAL_NUMBER` selection below were built and tested, then dropped for a smaller change. Blinka now raises an error if more than one board with the USB ID it's opening is plugged in. The error lists each board's product name and serial number. Branch `u2if-single-board`; PR draft `docs/superpowers/prs/2026-12-03-blinka-u2if-single-board-pr.md`.
- **Why only the same USB ID:** that's the case where the HID device and serial port can land on different boards. A Blinka list of all u2if USB IDs was tried and dropped. The list already exists in platformdetect and in Blinka's board modules, and a third copy would drift.
- **Mixed board types** (say a Pico and a KB2040): Blinka opens whichever type platformdetect picks, and it's the only board of that type, so HID and serial port match. Making the pick itself fail belongs in platformdetect, which owns the list (`chip.py` and `_rp2040_u2if_id()` in `board.py`). Not started.
- **Tested on hardware:** with two Picos plus a KB2040, main's board type changed between runs, and in 3 of 5 Pico runs HID and the serial port were on different Picos. With the check and all three plugged in, the runs that picked the Pico board raised the error (6 of 8), and the runs that picked the KB2040 opened it (2 of 8). So whether it fails depends on platformdetect's pick. A Pico plus a KB2040 opens in 6 of 6 runs, with the type changing between runs but HID and the serial port always on the same board. The KB2040 alone opens, with GPIO, SPI and NeoPixel working.
- **The sections below** describe the dropped design and are kept for reference. The MCP2221 parts weren't pursued.

## The problem

Blinka finds a HID-based adapter by its USB vendor:product pair alone, and takes the first match each time.

**u2if** (`cafe:4005` for a Pico) does this in four places:
1. **Detection.** `adafruit_platformdetect` (`chip.py`, then `_rp2040_u2if_id()` in `board.py`) takes the first `hid.enumerate()` entry with a known pair.
2. **HID.** Importing the board module (e.g. `board/pico_u2if.py`) calls `rp2040_u2if.open(0xCAFE, 0x4005)`, and hidapi opens the first matching device.
3. **Reset reopen.** `_reset()` sends `SYS_RESET`, closes, waits `RP2040_U2IF_RESET_DELAY` (1 s), then reopens by vid:pid.
4. **Serial port.** `_open_serial()` on the streaming branch, and `neopixel_write()` on `main`, open the first `list_ports.comports()` entry with the same vid:pid.

**MCP2221** (`04d8:00dd`) does the same:
- detection by vid:pid;
- `MCP2221.__init__` opens with `hid.open(MCP2221.VID, MCP2221.PID)`;
- `_reset()` reopens by vid:pid after `BLINKA_MCP2221_RESET_DELAY` (0.5 s).

It uses only HID, so it has no serial-port pairing problem.

**Other adapters:**
- **MCP2222:** Blinka calls `pymcp2222.MCP2222Device().open()` with no arguments. Whether `pymcp2222` can pick a device hasn't been checked.
- **FT232H / FT2232H:** already selectable. `BLINKA_FT232H` (and `BLINKA_FTX232H_n`) can hold a full pyftdi URL, such as `ftdi://ftdi:232h:<serial>/1`, and Blinka uses it as given. This is the model to follow.

**Precedent in u2if's own Python library:** `source/machine/` in `adafruit/u2if` already does what this follow-up proposes for Blinka. It's the CPython host library the u2if examples use, and it imitates MicroPython's `machine` module; it isn't MicroPython or CircuitPython.
- **Choosing a board:** `machine.select_interface("0xE660...")` (in `source/machine/__init__.py`) creates `Device(serial_number_str=sn)`.
- **HID:** `Device` (`source/machine/u2if.py`) goes through its list of known vendor:product pairs and opens HID with `hid.Device(vid, pid, serial)`. It reads the board's serial number, sends `SYS_RESET`, waits 1 s, and reopens with that serial number, so the reopen after the reset stays on the same board (Step 1 below).
- **Serial port:** `helper.find_serial_port(vid, pid, serial)` matches the serial port on vendor:product *and* serial number. With no serial number given, it takes the first board and still uses that board's serial number to find its port.
- **Finding serial numbers:** `machine.unique_id()` returns the serial number, and `examples/machine_info.py` prints it. `examples/select_interface.py` shows how to choose a board.
- **One board per program:** `Device` is a singleton, so `select_interface()` must be called before anything else uses the board.

**What differs in Blinka:**
- Importing `board` opens the device before user code runs, so a call like `select_interface()` would come too late. Blinka needs an environment variable instead (Step 2 below).
- Cite this library in the Blinka PR, to show the approach already works with the same firmware.

## What can go wrong with two of the same adapter

- **No choice.** The program gets whichever board is found first, and there's no way to ask for a particular one.
- **The reset reopen can switch boards.**
  - While the board that was reset is still reconnecting, the other board is the only match.
  - The reopen can therefore open the board that *wasn't* reset, and the program carries on with it.
  - This affects both u2if and MCP2221 with the default reset delay.
- **u2if only: HID and the serial port can be on different boards.**
  - Nothing ties the HID device and the serial port to the same physical board.
  - The board that got the announce waits for stream data that never arrives, and the write fails with a timeout.
  - The other board gets bytes on its serial port with no announce. What its firmware does with them hasn't been checked.
- **One process, one board.** Blinka loads one `board` module and has one module-level driver object (`rp2040_u2if`, `mcp2221`). One program can't drive two boards at once. Changing that is out of scope.

## What identifies a board

- Each board has a USB serial number.
- On u2if, the HID and serial-port interfaces report the same one, the chip's unique ID.
  - On this Mac, hidapi's `serial_number` and pyserial's `port.serial_number` both give `0xE660D05113227730`.
  - Port names can't be used. On macOS, `/dev/cu.usbmodem1101` comes from the USB location ID (`0x00110000`) plus the interface number. The 18-character serial number is longer than macOS will use in a name.
- MCP2221 boards have a serial number too. Check whether hidapi reports one, and whether it's unique per chip, before relying on it.

## Proposed fix

The fix is Blinka-only, in two steps. Step 1 is the low-impact, high-value part and can go on its own.

**Superseded 2026-12-03** by the single-board check (see the decision at the top of this section). The priority note below is kept for reference.

**Priority (decided 2026-12-03): Step 1's u2if part is the highest-priority follow-up in this plan.** That part is opening the serial port with the same USB serial number as the HID device.
- It's the smallest change and removes the worst failure: HID commands going to one board while stream data goes to another.
- It's what u2if's own library already does (`helper.find_serial_port(vid, pid, serial)`; see the precedent above).
- Do it before the thread-safety lock and the firmware-features follow-up.

**Step 1: pin to the board first opened (no new settings).**
- After the first `hid.open()`, read `self._hid.get_serial_number_string()` and keep it.
- In `_reset()`, reopen with `hid.open(vid, pid, serial)`. This fixes the switch during the reset reopen for both adapters.
- u2if: in `_open_serial()` and `neopixel_write()`, match `port.serial_number` as well as vid:pid.
- If the serial number is missing or empty, keep today's vid:pid behaviour.
- This makes two boards plugged in *safe*, but it doesn't choose between them.

**Step 2: choose a board by serial number.**
- New environment variables, read before `import board`, like the existing `BLINKA_*` settings: `BLINKA_U2IF_SERIAL` and `BLINKA_MCP2221_SERIAL`.
  - It can't be a Python call. Importing `board` already opens the device.
- `open()` passes the value to the first `hid.open(vid, pid, serial)`, and Step 1 keeps everything on that board.
- **Two of the same board type** (two Picos, or two MCP2221s): no `adafruit_platformdetect` change is needed. Detection gives the same board id whichever is found first.
- **Two different u2if board types** (e.g. a Pico and a Feather RP2040): `BLINKA_FORCECHIP=RP2040_U2IF` plus `BLINKA_FORCEBOARD=PICO_U2IF` or `FEATHER_U2IF` should already work today, because platformdetect checks those first and each board module opens its own vid:pid. Not tested.
- Optional, as a second PR to `Adafruit_Python_PlatformDetect`: have detection honour the serial-number variables, so a mismatched serial number fails at detection rather than at open.
- Document how to list serial numbers, e.g. `hid.enumerate(0xCAFE, 0x4005)` or `hid.enumerate(0x04D8, 0x00DD)`, or add a small helper script.

**To check:**
- pyserial reports the same serial number as hidapi on Linux and Windows. On Windows, composite devices can report the parent device's details.
- `pymcp2222`'s `open()` arguments, to decide whether MCP2222 can join this change.

## Tests

- **Unit:**
  - A fake hid module with two devices with the same vid:pid. Assert that `_reset()` reopens the device with the first serial number.
  - With `BLINKA_*_SERIAL` set, the named device is opened.
  - u2if: fake `comports()` listing the two boards' ports in the opposite order to HID. Assert that the port matching the HID serial number is opened.
  - A missing serial number falls back to vid:pid.
- **Hardware:**
  - Two Picos plugged in at once. With and without `BLINKA_U2IF_SERIAL`, check that HID, streamed SPI, NeoPixel and the reset reopen all stay on one board, e.g. by toggling an LED pin.
  - The same with two MCP2221s, if available.

---

# Follow-up: firmware features Blinka doesn't use yet (separate Blinka PRs)

**Reviewed 2026-12-03** by reading the firmware, u2if's own `machine` library and Blinka `upstream/main`. Nothing has been tried yet. Not part of this plan's phases.

The u2if firmware has three features that u2if's own library uses and Blinka doesn't. None of them has a direct CircuitPython API.

## GPIO edge events

**Firmware:**
- `GPIO_SET_IRQ` (0x23): `| ID | GP | EVENT (rising, falling or both) | DEBOUNCED |`.
- **Raw mode:** SDK GPIO interrupts.
- **Debounced mode:**
  - a 1 ms timer;
  - an edge is accepted after 3 ms stable for a press, or 20 ms for a release;
  - 32-bit masks, so GP0–31 only.
- **Fetching:** events go into a 60-event buffer, and the host fetches them with `GPIO_GET_IRQ` (0x24). Each event is one byte: GP number in bits 0–5, edge in bits 6–7.
- **Overflow:** once 60 are waiting, more edges are dropped silently.
- **Nothing is pushed to the host.** u2if's library has `Pin.irq(handler=...)`, but the handlers only run when the program calls `Pin.process_irq()`, which polls (`examples/rotary_encoder.py`, `examples/external/rotary.py`).

**In Blinka:**
- **No callbacks.** CircuitPython has no pin-interrupt callback API, so Blinka shouldn't add one.
- **The polled CircuitPython APIs fit:**
  - **`keypad.Keys` (Blinka has a generic `src/keypad.py`).**
    - It starts a background thread that reads each pin through `digitalio`. On u2if that's one HID round trip per key per scan, made from a second thread, so the thread-safety issue applies (see "Follow-up: thread safety").
    - Presses shorter than the scan interval are missed.
    - **u2if backend:** set debounced edge events on the key pins. Each scan is then one `GPIO_GET_IRQ` for all keys, and presses between scans aren't lost (up to 60 events).
  - **`rotaryio.IncrementalEncoder`.** Blinka raises `NotImplementedError` on non-Linux boards. A u2if backend could decode raw A/B edge events, as u2if's `external/rotary.py` does. That's fine for a knob turned by hand. A fast encoder overflows the 60-event buffer between polls.
  - **`countio.Counter`.** Blinka doesn't have the module. Counting edge events works for slow signals only, because of the buffer limit.

## Pin groups

**Firmware:**
- `GROUP_GPIO_SET_VALUES` (0x28): `| ID | MASK[4] | VALUES[4] |`. Sets any of GP0–31 in one command.
- `GROUP_GPIO_GET_ALL_VALUES` (0x29): returns all 32 pin levels in one response.
- The pins must be set up first with the normal GPIO commands.

**In Blinka:**
- There's no CircuitPython API for writing several pins at once, so this can't be a user-facing feature.
- It's useful inside a u2if `keypad` backend:
  - `Keys`: one round trip per scan instead of one per key.
  - `KeyMatrix`: per row, one group write to drive the row and one group read for the columns. That's 2 round trips per row instead of one per pin.
- A group read is the simple option for `Keys` when debounced edge events aren't wanted. Debounce on the host then, the way the generic `keypad` does.

## I2S output

**Firmware:**
- I2S output to a DAC or amplifier only: stereo, 16 bits per channel, through PIO and DMA.
- `I2S_WRITE_BUFFER` (0xB3) announces up to 4,000 bytes over HID, the samples follow on the serial port, and a completion report comes back.
- This is the same shape as the streamed SPI writes, so the streaming code here is the model.
- **Only in the `pico_i2s` release build** (`I2S_ALLOW=1`), only for the Pico, with fixed pins GP10 clock, GP11 word select and GP12 data. `board_config.h` says it uses a lot of RAM.

**In Blinka:**
- **The CircuitPython API is `audiobusio.I2SOut(bit_clock, word_select, data)`,** plus samples from `audiocore.WaveFile` or `RawSample`, played in the background with `play()`, `stop()` and `playing`. Blinka has none of these modules.
- **Feeding it:**
  - Background playback needs a thread feeding the firmware. 44.1 kHz stereo is 176 KB/s, about 44 announces a second.
  - That depends on the thread-safety follow-up.
  - It's close to the release firmware's serial-port speed (about 270 KB/s), but comfortable on the pico-sdk 2.2.0 build (about 780 KB/s).
- **Firmware error codes:** "too many bytes" and "no buffer available". The second suggests a buffer queue; check how many buffers it has before designing double buffering.
- **Low priority:** a whole new module family for one firmware build.

## Order

1. **u2if `keypad` backend.**
   - Speeds up a module Blinka already has, and stops missed presses.
   - Use group reads for `Keys` and `KeyMatrix`, with debounced edge events as an option for `Keys`.
   - Needs the thread-safety lock first, or scanning on demand in `events.get()` instead of in a thread. That's simpler, but it differs from CircuitPython, where scanning happens in the background.
2. **`rotaryio` on u2if, from edge events.** Documented as suitable for hand-turned encoders.
3. **`countio`.** Only if someone needs it.
4. **`audiobusio.I2SOut`.** Only if there's demand. Pico `pico_i2s` build only.

**Tests:**
- **Unit:** a fake HID that returns `GPIO_GET_IRQ` and `GROUP_GPIO_GET_ALL_VALUES` responses. Check the event decoding, the 60-event overflow, and the `KeyMatrix` row and column mapping.
- **Hardware:**
  - buttons on the Pico Explorer Base (A, B, X, Y);
  - a hand-turned rotary encoder;
  - for I2S, a Pico flashed with `pico_i2s` and an I2S amplifier.
