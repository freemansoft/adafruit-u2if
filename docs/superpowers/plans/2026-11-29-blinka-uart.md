# u2if UART for Blinka Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Make `busio.UART` work in Adafruit Blinka on RP2040 boards running u2if firmware (adafruit/u2if#21).

**Architecture:** The u2if firmware already bridges UART0/UART1 over HID commands `0x50–0x53` (UART1 at `+0x70`), and this repo's `machine.UART` already uses them. Blinka has no UART backend for u2if, so `busio.UART` falls through to `from machine import UART` and fails. The work is:

1. **Firmware (this repo):** small, backward-compatible fixes (frame format, real deinit, overrun reporting, a status command) and a version bump to 0.7.0.
2. **Blinka (fork of adafruit/Adafruit_Blinka):** a `rp2040_u2if/uart.py` backend, helper methods in `rp2040_u2if.py`, a single hook in `busio.UART.__init__`, and `TX`/`RX` board aliases.

**Tech Stack:** C++ / Pico SDK 2.2.0 / TinyUSB HID (firmware); Python 3, hidapi, pytest (Blinka and this repo's host library).

---

## Background facts (verified by reading code on 2026-11-29)

- Every u2if exchange is host-initiated: the host writes a 64-byte HID report and reads one 64-byte response. Input is **polled**. The firmware buffers input between polls (UART: 512-byte queue per port; GPIO edges: 60-event buffer fetched with `GPIO_GET_IRQ`), but nothing pushes input to the host. See "Non-goals".
- Both host libraries pad reports with zeros to 64 bytes (`source/machine/u2if.py:59`, Blinka `rp2040_u2if.py` `_hid_xfer`). So **new trailing fields where 0 means "default" are backward compatible**.
- UART pins are fixed per board in `firmware/source/board_config.h.in`:

  | Firmware `BOARD` | Blinka board id | UART index → (TX, RX) |
  |---|---|---|
  | PICO | `PICO_U2IF` | 0 → (GP0, GP1), 1 → (GP8, GP9) |
  | FEATHER, FEATHER_EPD, FEATHER_RFM, FEATHER_CAN | `FEATHER_*_U2IF` | 0 → (GP0, GP1) |
  | ITSYBITSY | `ITSYBITSY_U2IF` | 0 → (GP0, GP1) |
  | KB2040 | `KB2040_U2IF` | 0 → (GP0, GP1) |
  | QTPY | `QTPY_U2IF` | 1 → (GP20, GP5) |
  | QT2040_TRINKEY | `QT2040_TRINKEY_U2IF` | 0 → (GP1, GP2) |
  | (none) | `MACROPAD_U2IF`, `RP2040_ONE_U2IF`, `RADXA_X4_U2IF` | no UART in this firmware: raise `NotImplementedError` |

- Blinka's `busio.UART` converts parity before calling the backend: `UART.Parity.EVEN → 0`, `UART.Parity.ODD → 1`, `None → None` (MicroPython convention). The Pico SDK enum is `UART_PARITY_NONE=0, EVEN=1, ODD=2`. **These differ; translate carefully.**
- Toolchain on this Mac: `arm-none-eabi-gcc` and `cmake` are installed. `nproc` is not, so `firmware/build-all.sh` fails on macOS as written.

## Findings (2026-12-03)

**Setup:**
- Hardware: a Pico on a Pimoroni Pico Explorer Base, running the u2if v0.6.0 release UF2.
- Code read: Blinka `upstream/main` `busio.py`, and the firmware on pico-sdk 2.2.0.

**Tested on the board:**
- **`busio.UART` fails on u2if today.** `busio.UART(board.GP0, board.GP1)` raises `ModuleNotFoundError: No module named 'machine'`.
  - The error comes from `from machine import UART` in the final `else` of the backend `if/elif` chain.
  - That happens before `from microcontroller.pin import uartPorts` runs. (`rp2040_u2if/pin.py` has no `uartPorts` either.)
  - So Task 14's hook has to go ahead of the whole chain.

**From reading the code, not tested:**
- **`UARTn_WRITE` blocks the whole firmware.**
  - `Uart::write` calls `uart_putc_raw`, which spins until the 32-byte TX FIFO has room.
  - `processCmd` runs inside `tud_task()`, so while it spins:
    - no other command runs;
    - `Uart::task()` doesn't empty RX into the 512-byte queue.
  - The 32-byte RX FIFO is then the only receive buffer.
- **Predicted: long loopback writes lose data at any baud rate.**
  - Chunk 1 of a 62-byte write: 32 bytes go into the FIFO, and the firmware waits about 30 character times. About 30 bytes come back into the RX FIFO.
  - The main loop then empties RX before chunk 2.
  - Chunk 2 starts with the TX FIFO nearly full, so it waits about 61 character times. About 61 bytes arrive into a 32-byte RX FIFO, and about 29 are lost.
  - The loss is counted in characters, so the baud rate doesn't change it.
  - So Task 2's 300-byte round trip should fail even after Tasks 3–7.
  - The same applies when a peer device sends while the host is writing.
  - Task 5's `OE` flag would report it.
- **Proposed fix, to add to Part A (with Task 4 or 5).**
  - In `Uart::write`, while `!uart_is_writable`, move readable RX bytes into `_rxUartQueue`, using the same logic as `task()`.
  - Or call the RX part of `task()` between bytes.
  - Check it with the 300-byte loopback at 9600 and at 115200.
- **The u2if USB serial (CDC) port is not a UART bridge.**
  - It's the data channel for the stream commands (see the debug-log-cdc plan).
  - A Blinka backend has to use the HID `UARTn_*` commands.
- **Thread safety.**
  - UART commands share the single HID request/response path with I2C, SPI and GPIO.
  - Polling a UART from a background thread while other code uses the board needs a lock.
  - The proposed per-device `RLock` covers this case. See "Follow-up: thread safety" in the I2C/SPI streaming plan.
  - Until then, `rp2040_u2if/uart.py` should say so in its docstring.

**MCP2221A, for comparison:**
- **No Blinka UART backend either.** It hits the same `machine` fallthrough, and `microcontroller/mcp2221/` has no `uart.py`. GP0/GP1 can only be set as UART activity LEDs.
- **It doesn't need one.**
  - The chip is a composite USB device: HID for I2C/GPIO/ADC/DAC, and a hardware USB serial (CDC) bridge for its UART.
  - The OS exposes the bridge as a serial port (`/dev/tty.usbmodem*`, `/dev/ttyACM*`, `COMx`), and you open it with pyserial.
  - The bridge has its own USB endpoints, separate from HID. So it isn't polled by the host, and it needs no lock against Blinka's I2C/GPIO traffic.
  - The baud rate is set through the serial port settings. There's no RTS/CTS.
  - Source: the datasheet and Adafruit's MCP2221 guide; not tested here.
- **Out of scope here.** If wanted, an MCP2221 `busio.UART` would be a separate, small change: a pyserial wrapper that finds the port by USB VID/PID (04D8:00DD).

## Wire protocol v2 (UART part only)

Unchanged commands keep their layout. Changes are additive.

```
UARTn_INIT    0x50 / 0xC0
  request : | ID | MODE (unused) | BAUD[4] LE | DATA_BITS | PARITY | STOP_BITS |
            DATA_BITS 0 => 8, else 5..8
            PARITY    0 = none, 1 = even, 2 = odd   (Pico SDK enum)
            STOP_BITS 0 => 1, else 1..2
  response: | ID | OK/NOK | ACTUAL_BAUD[4] LE |     (NOK on invalid fields)
            Init also empties the RX queue and clears status flags.

UARTn_DEINIT  0x51 / 0xC1   now really deinitializes (see Task 4)
UARTn_WRITE   0x52 / 0xC2   unchanged: | ID | N (<=62) | PAYLOAD |
UARTn_READ    0x53 / 0xC3   unchanged: response | ID | OK | N (<=61) | PAYLOAD |

UARTn_STATUS  0x54 / 0xC4   NEW
  request : | ID |
  response: | ID | OK | RX_LEVEL[2] LE | FLAGS |
            FLAGS bit0 = hardware RX overrun since last STATUS
            FLAGS bit1 = RX queue was full since last STATUS
            Reading STATUS clears FLAGS.
```

Firmware 0.6.x answers `NOT_CONCERNED` to `STATUS` and ignores the format bytes. Hosts detect support with `SYS_GET_VN` (0x12) ≥ 0.7.0.

## Non-goals

- **Push or interrupt delivery of input.** The host `read_hid` in this repo drops reports whose ID doesn't match (`source/machine/u2if.py:69`), and Blinka reads exactly one response per request. Unsolicited input reports would need a host reader thread in both libraries. Polling is enough for UART at ≤115200 baud.
- A combined "poll everything" command for several inputs at once (UART0 + UART1 + GPIO IRQs). Possible later; see Part C.
- Hardware flow control (RTS/CTS), runtime pin remapping, adding UART to boards that lack it.

---

## Part A: Firmware and host library (this repo, branch `feature/blinka-uart`)

### Task 1: Baseline build

**Files:** none changed.

**Step 1: Base the branch on the SDK upgrade.**
- Upstream `main` is still on pico-sdk 1.1.0. This plan's firmware APIs were checked against 2.1.0; the branch carries 2.2.0, which keeps them, so it builds on `feature/pico-sdk-2.2.0`, which also carries the `StreamBuffer.h` include fix newer GCC needs.
- The existing `feature/blinka-uart` points at the old `feature/update_ci_existing_boards` tip and has no commits of its own, so recreate it:

```bash
git switch -C feature/blinka-uart feature/pico-sdk-2.2.0
```

Once `feature/pico-sdk-2.2.0` is merged upstream, rebase onto `main` instead.

**Step 2: Make sure the SDK submodule is populated.**

```bash
git submodule update --init --recursive
```

**Step 3: Build the Pico image.**

```bash
cmake -S firmware/source -B build/pico -DBOARD=PICO -DI2S_ALLOW=0 -DWS2812_ENABLED=1 -DWS2812_SIZE=1000 -DHUB75_ALLOW=0
```

```bash
cmake --build build/pico -j "$(sysctl -n hw.ncpu)"
```

Expected: `build/pico/u2if.uf2` exists. (`build` is gitignored.)

**Step 4: Flash and smoke-test the existing UART.** Hold BOOTSEL, plug in the Pico, copy `build/pico/u2if.uf2` to the drive. Jumper GP0 → GP1.

### Task 2: Loopback test script (write it first; it must fail on 0.6.0)

**Files:**
- Create: `examples/uart_loopback.py`

**Step 1: Write the script.** It uses this repo's `machine` package and checks: 8N1 round trip at 9600 and 115200, a 300-byte write (forces chunking), 7E1 and 8O2 round trips, `status()` returning `rx_level`, and `deinit()` then `init()` again.

```python
"""UART loopback self-test. Jumper TX to RX first (Pico UART0: GP0 -> GP1)."""
import sys
import time
from machine import UART

def roundtrip(uart, payload, timeout=1.0):
    uart.write(payload)
    got = bytes(uart.read(len(payload), timeout=timeout))
    assert got == payload, f"sent {payload!r}, got {got!r}"

uart = UART(int(sys.argv[1]) if len(sys.argv) > 1 else 0)
for baud, bits, parity, stop in [(9600, 8, None, 1), (115200, 8, None, 1),
                                 (115200, 7, 0, 1), (115200, 8, 1, 2)]:
    uart.init(baud, bits=bits, parity=parity, stop=stop)
    payload = bytes(range(0x20, 0x7F)) if bits == 7 else bytes(range(256))
    roundtrip(uart, payload[:40])
    roundtrip(uart, (payload * 2)[:300])
    uart.write(b"abc")
    time.sleep(0.05)
    level, flags = uart.status()
    assert level == 3 and flags == 0, (level, flags)
    uart.read(3, timeout=1.0)
    uart.deinit()
    print(f"ok {baud} {bits}{'NEO'[0 if parity is None else parity + 1]}{stop}")
print("PASS")
```

**Step 2: Run it against firmware 0.6.0.**

```bash
PYTHONPATH=source python examples/uart_loopback.py 0
```

Expected: FAIL with `TypeError` on `init(..., bits=...)` (host library doesn't accept format yet). That's the red step.

### Task 3: Firmware INIT with frame format and actual baud

**Files:**
- Modify: `firmware/source/interfaces/Uart.h`
- Modify: `firmware/source/interfaces/Uart.cpp`
- Modify: `firmware/source/interfaces/PicoInterfacesBoard.h` (protocol comments)

**Step 1:** Change `init(const uint8_t *cmd)` to `init(const uint8_t *cmd, uint8_t *response)` and update the call in `process()`.

**Step 2:** Implement:

```cpp
CmdStatus Uart::init(uint8_t const *cmd, uint8_t *response) {
    const uint32_t baudrate = convertBytesToUInt32(&cmd[2]);
    const uint dataBits = cmd[6] == 0 ? 8 : cmd[6];
    const uint stopBits = cmd[8] == 0 ? 1 : cmd[8];
    if (baudrate == 0 || dataBits < 5 || dataBits > 8 || stopBits > 2 || cmd[7] > 2) {
        return CmdStatus::NOK;
    }
    const uint actual = uart_init(_uartInst, baudrate);
    uart_set_format(_uartInst, dataBits, stopBits, static_cast<uart_parity_t>(cmd[7]));
    gpio_set_function(_txGP, GPIO_FUNC_UART);
    gpio_set_function(_rxGP, GPIO_FUNC_UART);
    drainRxQueue();
    _overrun = false;
    _queueFull = false;
    convertUInt32ToBytes(actual, &response[2]);
    setInterfaceState(InterfaceState::INTIALIZED);
    return CmdStatus::OK;
}
```

Add `void drainRxQueue()` (loop `queue_try_remove` until empty) and `bool _overrun, _queueFull` members.

**Step 3:** Update the `UART0_INIT` comment in `PicoInterfacesBoard.h` to the v2 layout above.

**Step 4:** Build (Task 1, Step 3). Expected: no warnings from `Uart.cpp`.

### Task 4: Firmware DEINIT

**Files:**
- Modify: `firmware/source/interfaces/Uart.cpp`

```cpp
CmdStatus Uart::deInit() {
    if (getInterfaceState() == InterfaceState::INTIALIZED) {
        uart_deinit(_uartInst);
        gpio_set_function(_txGP, GPIO_FUNC_NULL);
        gpio_set_function(_rxGP, GPIO_FUNC_NULL);
    }
    drainRxQueue();
    setInterfaceState(InterfaceState::NOT_INITIALIZED);
    return CmdStatus::OK;
}
```

`GPIO_FUNC_NULL` releases the pins so `GPIO_INIT_PIN` can use them afterwards.

### Task 5: Firmware overrun tracking and STATUS command

**Files:**
- Modify: `firmware/source/interfaces/PicoInterfacesBoard.h` (add `UART0_STATUS = 0x54`, `UART1_STATUS = UART0_STATUS + UART0_UART1_OFFSET`)
- Modify: `firmware/source/interfaces/Uart.h`, `Uart.cpp`

**Step 1:** In `task()`, after the read loop:

```cpp
uart_hw_t *hw = uart_get_hw(_uartInst);
if (hw->rsr & UART_UARTRSR_OE_BITS) {
    _overrun = true;
    hw->rsr = UART_UARTRSR_BITS;   // any write clears the error bits
}
if (uart_is_readable(_uartInst) && queue_is_full(&_rxUartQueue)) {
    _queueFull = true;
}
```

Note: `task()` already limits each pass to the free queue space, so bytes are not dropped in software. Loss happens when the 32-byte hardware FIFO overruns while the queue is full, which the `OE` bit catches.

**Step 2:** Add `status()` and dispatch it in `process()`:

```cpp
CmdStatus Uart::status(uint8_t *response) {
    convertUInt16ToBytes(static_cast<uint16_t>(queue_get_level(&_rxUartQueue)), &response[2]);
    response[4] = (_overrun ? 0x01 : 0x00) | (_queueFull ? 0x02 : 0x00);
    _overrun = false;
    _queueFull = false;
    return CmdStatus::OK;
}
```

**Step 3:** Build. Expected: clean.

### Task 6: Version bump

**Files:**
- Modify: `firmware/source/CMakeLists.txt:10` → `project(u2if VERSION "0.7.0")`

### Task 7: Host library (`machine.UART`) catches up

**Files:**
- Modify: `source/machine/u2if_const.py` (add `UART0_STATUS = 0x54`, `UART1_STATUS`; update INIT comment)
- Modify: `source/machine/uart.py`

**Step 1:** `init(self, baudrate=9600, bits=8, parity=None, stop=1)`. Encode parity for the wire as `{None: 0, 0: 1, 1: 2}[parity]` (MicroPython in, SDK enum out). Append `bytes([bits, wire_parity, stop])` after the baud. Raise `ValueError` on `NOK`. Clear `self._rx_buffer` on init.

**Step 2:** `deinit()` sets `self._initialized = False` (currently it never does).

**Step 3:** Add `status()` returning `(rx_level, flags)` from `UARTn_STATUS`. Add the host-side `self._rx_buffer.qsize()` to `rx_level` so the number means "bytes not yet returned to the caller".

### Task 8: Verify on hardware (green step)

**Step 1:** Build and flash 0.7.0 (Task 1, Steps 3–4).

**Step 2:**

```bash
PYTHONPATH=source python examples/uart_loopback.py 0
```

Expected: four `ok …` lines then `PASS`.

**Step 3:** Repeat with `1` after moving the jumper to GP8 → GP9.

**Step 4 (optional, real parity check):** Loopback can't prove the parity bit is right because both ends share a config. Connect a USB-serial adapter to GP0/GP1, open it with `pyserial` at 115200 7E1, and check bytes pass both ways.

**Step 5: Back-compat check.** Flash a 0.6.0 release image. Run `examples/uart_rw.py` with the new host library and confirm 8N1 still works (format bytes ignored).

### Task 9: Build every board and commit

**Step 1:** `build-all.sh` uses `nproc`. Either install coreutils (`brew install coreutils`, which provides `gnproc`, then alias it) or change the script to fall back: `CORES_NB=$(nproc --all 2>/dev/null || sysctl -n hw.ncpu)`.

**Step 2:**

```bash
cd firmware && ./build-all.sh
```

Expected: ten `u2if_*_v0.7.0.uf2` files in `firmware/release/`.

**Step 3:** Commit in small pieces: firmware INIT/DEINIT, STATUS, version bump, host library, example. Push the branch to `origin` and check that `.github/workflows/build_uf2.yml` passes.

**Step 4:** Open a PR against `adafruit/u2if` that references issue #21 and includes the protocol table above.

---

## Part B: Blinka (fork of adafruit/Adafruit_Blinka)

Basic 8N1 works against firmware 0.6.0, so this can start before Part A merges. Frame format and `STATUS` are used only when the firmware reports ≥ 0.7.0.

### Task 10: Set up the fork

```bash
gh repo fork adafruit/Adafruit_Blinka --clone
```

```bash
cd Adafruit_Blinka && git switch -c u2if-uart && python -m pip install -e . pytest
```

```bash
python -m pytest tests -q
```

Expected: the existing suite passes. Record the count.

### Task 11: Unit tests for the backend (write first)

**Files:**
- Create: `tests/test_rp2040_u2if_uart.py`

Follow the style of `tests/test_busio_i2c.py`: no board detection, no hardware. Build a `FakeHid` with `write(report)` that records reports and `read(64)` that returns scripted responses. Point the backend's helper at it.

Cases:

1. `UART(0, baudrate=9600)` sends `50 00 80 25 00 00 08 00 01` and accepts an `OK` response.
2. Parity translation: Blinka `0` (even) → wire `1`; Blinka `1` (odd) → wire `2`; `None` → `0`.
3. Firmware 0.6.0 plus `bits=7` raises `NotImplementedError` with a "firmware ≥ 0.7.0" message.
4. `write(b"x" * 100)` sends two `0x52` reports with payload lengths 62 and 38, and returns 100.
5. `read(5)` assembles bytes across two `0x53` responses (3 bytes, then 2).
6. `read(5)` with no data returns `None` after `timeout`. Use `timeout=0.05` to keep it fast.
7. `readline()` returns through `b"\n"` and leaves the rest buffered for the next `read`.
8. Index 1 uses IDs `0xC0`–`0xC4`.
9. `in_waiting` on 0.7.0 uses `0x54`; on 0.6.0 it drains with `0x53` into the host buffer.
10. Pin lookup: `(GP0, GP1)` on `PICO_U2IF` → index 0; `(GP2, GP3)` → `ValueError` listing valid pairs; `MACROPAD_U2IF` → `NotImplementedError`.

```bash
python -m pytest tests/test_rp2040_u2if_uart.py -q
```

Expected: FAIL (module doesn't exist).

### Task 12: Helper methods in `rp2040_u2if.py`

**Files:**
- Modify: `src/adafruit_blinka/microcontroller/rp2040_u2if/rp2040_u2if.py`

**Step 1:** Constants: `SYS_GET_VN = 0x12`, `UART0_INIT = 0x50`, `UART0_DEINIT = 0x51`, `UART0_WRITE = 0x52`, `UART0_READ = 0x53`, `UART0_STATUS = 0x54`, `UART_INDEX_OFFSET = 0x70`.

**Step 2:** `firmware_version()`: send `SYS_GET_VN`, return `(major, minor, patch)` from `resp[2:5]`, cache it.

**Step 3:** Methods, each taking `index`:
- `uart_configure(index, baudrate, bits, wire_parity, stop)` returns the actual baud (or the requested one on 0.6.0).
- `uart_deinit(index)`.
- `uart_write(index, buf)` splits into 62-byte chunks.
- `uart_read(index)` returns `bytes` (≤ 61) from one `READ`.
- `uart_status(index)` returns `(rx_level, flags)`.

Replace the unused `self._uart_rx_buffer = None` with nothing (the buffer lives in the UART object).

### Task 13: `rp2040_u2if/uart.py`

**Files:**
- Create: `src/adafruit_blinka/microcontroller/rp2040_u2if/uart.py`

**Step 1:** A pin table keyed by board id, from the table in "Background facts":

```python
_UART_PINS = {
    ap_board.PICO_U2IF: ((0, 0, 1), (1, 8, 9)),
    ap_board.FEATHER_U2IF: ((0, 0, 1),),
    # ... FEATHER_CAN/EPD/RFM, ITSYBITSY, KB2040 same as FEATHER
    ap_board.QTPY_U2IF: ((1, 20, 5),),
    ap_board.QT2040_TRINKEY_U2IF: ((0, 1, 2),),
}
```

**Step 2:** `class UART` with `__init__(self, tx, rx, *, baudrate, bits, parity, stop, timeout, receiver_buffer_size)`:
- Look up `(tx.id, rx.id)` for `detector.board.id`; raise `ValueError` (unknown pair) or `NotImplementedError` (board has no UART).
- Translate parity `{None: 0, 0: 1, 1: 2}`.
- On firmware < 0.7.0 allow only 8N1.
- Keep a host `bytearray` RX buffer capped at `receiver_buffer_size`.

**Step 3:** CircuitPython semantics:
- `read(nbytes=None)`: poll `uart_read` until `nbytes` are buffered or `timeout` passes; with `nbytes=None`, keep reading until a poll returns nothing after `timeout`. Return `bytes`, or `None` if nothing arrived.
- `readinto(buf, nbytes=None)`: same, returns count or `None`.
- `readline()`: until `b"\n"` or timeout; `None` if empty.
- `write(buf)`: returns `len(buf)`.
- `in_waiting`, `reset_input_buffer()`, `baudrate` setter (re-runs `uart_configure`), `timeout` property, `deinit()`.

**Step 4:** Run the Task 11 tests. Expected: PASS.

### Task 14: The busio hook

**Files:**
- Modify: `src/busio.py` (`UART.__init__`)

Add **one** branch at the top of the backend selection, keyed on the chip so every u2if board is covered:

```python
if detector.chip.id == ap_chip.RP2040_U2IF:
    from adafruit_blinka.microcontroller.rp2040_u2if.uart import UART as _UART
    self._uart = _UART(tx, rx, baudrate=baudrate, bits=bits, parity=parity,
                       stop=stop, timeout=timeout,
                       receiver_buffer_size=receiver_buffer_size)
    return
```

It must come before the whole backend `if/elif` chain. The chain's final `else` runs `from machine import UART`, which raises `ModuleNotFoundError` on u2if, and the `from microcontroller.pin import uartPorts` line after it would fail too (see "Findings (2026-12-03)"). Set `self._baudrate` and `self._timeout` before returning, as the other paths do.

If maintainers prefer per-board branches (the I2C/SPI style), the same backend can expose `UART_Pico`, `UART_Feather`, … subclasses instead. Raise this in the PR description.

### Task 15: Board aliases

**Files:**
- Modify: `src/adafruit_blinka/board/pico_u2if.py`: `TX = TX0 = GP0`, `RX = RX0 = GP1`, `TX1 = GP8`, `RX1 = GP9`
- Modify: `feather_u2if.py`, `feather_epd_u2if.py`, `itsybitsy_u2if.py`: add `TX = GP0`, `RX = GP1` if missing
- Modify: `qtpy_u2if.py`: `TX = GP20`, `RX = GP5`
- Modify: `qt2040_trinkey_u2if.py`: `TX = GP1`, `RX = GP2`

Check each file first; `feather_can`, `feather_rfm`, `kb2040` and `rp2040_one` already define `TX`/`RX`.

### Task 16: Hardware test through Blinka

**Files:**
- Create: `examples/u2if_uart_loopback.py` in the Blinka fork (or keep it local)

```python
import board, busio
uart = busio.UART(board.TX, board.RX, baudrate=115200, timeout=1)
uart.write(b"hello u2if\n")
print(uart.readline())
uart.deinit()
```

```bash
BLINKA_U2IF=1 python examples/u2if_uart_loopback.py
```

Expected: `b'hello u2if\n'`. Run on firmware 0.6.0 (8N1 only) and 0.7.0.

### Task 17: Lint and PR

```bash
pre-commit run --all-files
```

```bash
python -m pytest tests -q
```

Expected: all green, with the new tests added to the Task 10 count. Open a PR to `adafruit/Adafruit_Blinka` linking adafruit/u2if#21 and the firmware PR. Say that formats other than 8N1 need firmware ≥ 0.7.0.

---

## Part C: Later, if polling isn't enough

- **Combined poll:** a `SYS_POLL` command returning RX levels for UART0/1 plus pending GPIO IRQ count in one round trip. Cuts host round trips when several inputs are active.
- **Push delivery:** have `Uart::task()` send unsolicited `UARTn_READ`-shaped reports when data arrives. This needs a host reader thread that routes reports by ID in both `source/machine/u2if.py` and Blinka's helper. Larger change; only worth it for high baud rates or latency-sensitive devices.

### Option: each UART as its own USB serial port (added 2026-12-03)

This is an alternative to the HID UART commands, not yet decided. The firmware would expose each enabled UART as a second (or third) USB serial (CDC) port and bridge it to the hardware UART. The MCP2221A works this way (see "Findings (2026-12-03)").

**What it gains:**
- **No host polling.** Received bytes wait in the USB stack and the firmware's CDC buffer until the host reads them.
- **Writes don't block the firmware.** Move bytes from CDC to the UART in `task()` while the TX FIFO has room, instead of spinning in `uart_putc_raw`. That avoids the RX overrun predicted in the findings.
- **Standard serial settings.** The host sets baud, data bits, parity and stop bits the normal way. The firmware applies them in `tud_cdc_line_coding_cb` with `uart_init` and `uart_set_format`. This replaces Part A's v2 `INIT` fields.
- **Separate from HID.** UART traffic doesn't share the HID request/response path, so it needs no lock against I2C, SPI or GPIO.
- **Simpler Blinka backend.** A pyserial wrapper, which an MCP2221 `busio.UART` could share.

**What it costs:**
- **The Pico's product ID changes.**
  - In `usb_descriptors.c`, the Pico's `USB_PID` is computed: `0x4000 | (CFG_TUD_CDC << 0) | (CFG_TUD_HID << 2) | ...`.
  - Setting `CFG_TUD_CDC` to 2 turns `cafe:4005` into `cafe:4006`. Neither `adafruit_platformdetect` nor Blinka's `pico_u2if.py` would find the board.
  - **Fix:** hard-code `USB_PID 0x4005` for the Pico, as the other boards already do.
  - The debug-log plan's second port has the same problem.
- **Host operating systems cache the interface layout.** Windows in particular remembers it by vendor:product. The extra ports should be a build option, off by default.
- **USB descriptors.**
  - Each serial port uses 2 interfaces and 3 endpoints.
  - Append the new ports after HID, so the existing interface numbers (0 and 1 for the stream port, 2 for HID) don't move.
  - Pick endpoint numbers that don't clash with the debug-log plan's `0x84/0x05/0x85`.
  - The RP2040 has endpoint numbers up to 15 in each direction, so two UART ports plus the debug log fit.
- **RAM.** TinyUSB gives every serial port the same RX and TX buffer sizes (`CFG_TUD_CDC_RX_BUFSIZE` and `CFG_TUD_CDC_TX_BUFSIZE`).
- **Pins.** The UART pins are still fixed per board.
  - Claim them when the host opens the port or sets its line coding.
  - Release them when the port is closed, so the GPIO commands can use them.
  - The HID `UARTn_*` commands must refuse while the port owns the UART, and the other way round.
- **Stream code.** `StreamedInterface` uses TinyUSB's single-instance `tud_cdc_*` calls, which always mean instance 0. That stays the stream port as long as it remains the first serial port in the descriptor.
- **Host libraries must pick the right port.** See below.

**Telling the ports apart**

Every port reports the same vendor:product (`cafe:4005`) and the same USB serial number. Matching on those alone, as Blinka's `_open_serial()` and u2if's `helper.find_serial_port()` do now, can open a UART port and send SPI or NeoPixel stream data out of the UART pins.

What tells the ports apart, as seen on the Pico on 2026-12-03 (`ioreg`):

```
U2IF@00110000
  "CDC Streamed data channel"@0   kUSBString = "CDC Streamed data channel"   bInterfaceNumber 0
  IOUSBHostInterface@1            bInterfaceNumber 1  ->  /dev/cu.usbmodem1101
  "HID Command channel"@2         kUSBString = "HID Command channel"         bInterfaceNumber 2
```

1. **Interface name.**
   - Give each port its own string descriptor, such as "u2if UART0" and "u2if UART1". The stream port is already "CDC Streamed data channel".
   - On Linux, pyserial returns the name as `port.interface`.
   - On macOS, pyserial returns `None`. The name is the `kUSBString` on the port's control interface in the IOKit tree, so reading it needs an IOKit lookup. Check whether `adafruit-board-toolkit`, which tells CircuitPython's console and data ports apart, already does this.
2. **Interface number.** The descriptors fix these numbers.
   - On macOS, the port name ends in the data interface number. In `usbmodem1101`, `11` comes from the location ID `0x00110000` and `01` is interface 1. A port with data interface 4 would end `1104`.
   - On Linux, pyserial's `location` ends in the interface number, such as `1-1.1:1.0`.
3. **Windows:** not checked.

**Selection rule for the stream port:** this extends the debug-log plan's Task 8 rule.
- Keep ports that match vid:pid, plus the USB serial number from HID (see "Follow-up: two USB adapters of the same kind plugged in at once" in the streaming plan).
- Prefer the port whose interface name is "CDC Streamed data channel".
- Without names (macOS without IOKit), take the lowest interface number.

The UART backend picks its port by the name "u2if UARTn", with its interface number as the fallback.

**Relation to Parts A and B:**
- If this option is chosen, the HID UART commands stay for older hosts and firmware.
- Part A's blocking-write fix (in the findings) is still worth doing for them.
- Decide before Part B, because it changes what the Blinka backend talks to.
