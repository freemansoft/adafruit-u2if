# u2if Debug Log Channel Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Let a developer watch firmware log output in a terminal while u2if is in normal use, without disturbing the HID command channel or the CDC data stream.

**Architecture:** Add a **second USB CDC-ACM interface** ("u2if Debug log") to the composite device. Route `printf` to it through a custom Pico SDK stdio driver that writes into a RAM ring buffer; the main loop drains the buffer to the second CDC port only when a terminal has it open. The feature is a build option (`U2IF_DEBUG_LOG`), **off by default**, because today's host libraries pick the first CDC port that matches VID/PID and could grab the wrong one.

**Tech Stack:** C++ / Pico SDK 2.2.0 / TinyUSB (firmware); Python 3, pyserial (host port selection).

---

## How the USB port is used today (verified 2026-11-30)

The firmware is a **composite USB device** (`bDeviceClass = TUSB_CLASS_MISC` with interface association descriptors, `firmware/source/usb_descriptors.c`) with two functions:

| Interface | Class | String | Endpoints | Purpose |
|---|---|---|---|---|
| 0–1 | CDC-ACM (shows as `/dev/cu.usbmodem*`, `/dev/ttyACM*`, `COMx`) | "CDC Streamed data channel" | `0x81` notif, `0x02` OUT, `0x82` IN | Raw bulk payloads only: after a HID command announces a transfer (`I2Cn_WRITE_FROM_UART`, `SPIn_WRITE_FROM_UART`, WS2812B, I2S, HUB75), the host writes the bytes here. Not a console. Baud and line settings are ignored. |
| 2 | HID generic in/out | "HID Command channel" | `0x03` OUT, `0x83` IN, 64-byte reports, 1 ms interval | Every command and response |

There is **no logging channel today**:

- `pico_enable_stdio_usb(u2if 0)` and `pico_enable_stdio_uart(u2if 0)` in `firmware/source/CMakeLists.txt`.
- All `printf` calls in `I2cMaster.cpp` and `I2s.cpp` are commented out.
- The only built-in option is `stdio_uart`, which uses UART0 (GP0/GP1) and therefore collides with the UART0 interface (see the comment at `main.cpp:134`). `stdio_usb` can't be used because the app owns the TinyUSB descriptors.
- Opening the existing CDC port in a terminal shows nothing useful, and typing into it would corrupt the next streamed transfer.

## Options considered

| Option | Extra hardware | Pins used | Host impact | Verdict |
|---|---|---|---|---|
| **A. Second CDC interface** | none | none | Host libraries must pick the right CDC port | **Chosen** |
| B. `stdio_uart` on spare pins + USB-serial adapter | adapter | 2 GPIO, a UART peripheral | none | Fallback when USB changes aren't wanted |
| C. SWD + SEGGER RTT via Debug Probe | probe | SWD pads | none | Good for deep debugging, not for "watch while it runs" on a bare board |
| D. HID `SYS_GET_LOG` command polled by the host | none | none | Logging competes with commands; needs a host poller | Rejected |

## Non-goals

- Interactive console or commands over the log port. Input on the log port is read and discarded (Task 6 adds an optional log-level command).
- Logging from interrupt handlers (e.g. `gpioCallback`). The ring buffer is protected for single-core main-loop use only; ISR logging would need a spin lock.

---

### Task 1: Baseline

**Step 1:** Work on its own branch, separate from the UART work:

```bash
git switch -c feature/debug-log-cdc feature/pico-sdk-2.2.0   # main once the SDK 2.2 upgrade is merged
```

**Step 2:** Build and flash the Pico image as in the UART plan's Task 1, then record what the host sees:

```bash
ls /dev/cu.usbmodem*
```

Expected: exactly one port.

```bash
python -c "import serial.tools.list_ports as l; [print(p.device, p.vid, p.pid, p.serial_number, p.location, p.interface) for p in l.comports()]"
```

Save the output. Task 5 uses it to decide how hosts tell the two CDC ports apart on macOS.

### Task 2: Build option

**Files:**
- Modify: `firmware/source/CMakeLists.txt`

```cmake
option(U2IF_DEBUG_LOG "Expose a second CDC port with firmware log output" OFF)
if(U2IF_DEBUG_LOG)
    target_compile_definitions(u2if PRIVATE U2IF_DEBUG_LOG=1)
    target_sources(u2if PRIVATE ${CMAKE_CURRENT_LIST_DIR}/DebugLog.cpp)
endif()
```

Leave `pico_enable_stdio_usb` and `pico_enable_stdio_uart` at 0. `pico_stdlib` already pulls in `pico_stdio`, which the custom driver needs.

### Task 3: USB descriptors for the second CDC

**Files:**
- Modify: `firmware/source/tusb_config.h`
- Modify: `firmware/source/usb_descriptors.c`

**Step 1: `tusb_config.h`.**

```c
#if U2IF_DEBUG_LOG
#define CFG_TUD_CDC             2
#else
#define CFG_TUD_CDC             1
#endif
```

**Keep the Pico's product ID** (found 2026-12-03). The Pico's `USB_PID` in `usb_descriptors.c` is computed as `0x4000 | (CFG_TUD_CDC << 0) | (CFG_TUD_HID << 2) | ...`, so `CFG_TUD_CDC 2` turns `cafe:4005` into `cafe:4006`. Neither `adafruit_platformdetect` nor Blinka's `pico_u2if.py` would find the board. Hard-code `#define USB_PID 0x4005` for the Pico, as the other boards already do.

TinyUSB uses the same RX/TX buffer sizes for every CDC instance. At today's `19*64*2` bytes each way that's about 4.9 KB more RAM for the log port. If that matters, shrink both sizes and check that streaming speed is unchanged (Task 7, Step 4).

**Step 2: interface numbers.** Append the log CDC **after** HID so existing interface numbers don't move:

```c
enum {
    ITF_NUM_CDC = 0,
    ITF_NUM_CDC_DATA,
    ITF_NUM_HID,
#if U2IF_DEBUG_LOG
    ITF_NUM_CDC_LOG,
    ITF_NUM_CDC_LOG_DATA,
#endif
    ITF_NUM_TOTAL
};
```

**Step 3: endpoints and descriptor.**

```c
#define EPNUM_CDC_LOG_NOTIF 0x84
#define EPNUM_CDC_LOG_OUT   0x05
#define EPNUM_CDC_LOG_IN    0x85
```

Add `TUD_CDC_DESC_LEN` to `CONFIG_TOTAL_LEN` when enabled, and append after the HID descriptor:

```c
#if U2IF_DEBUG_LOG
TUD_CDC_DESCRIPTOR(ITF_NUM_CDC_LOG, 6, EPNUM_CDC_LOG_NOTIF, 8,
                   EPNUM_CDC_LOG_OUT, EPNUM_CDC_LOG_IN, 64),
#endif
```

**Step 4: string 6.** Add `"u2if Debug log"` as index 6 in `string_desc_arr`. Hosts use this string to find (or avoid) the port.

**Step 5: build both ways.**

```bash
cmake -S firmware/source -B build/pico-log -DBOARD=PICO -DI2S_ALLOW=0 -DWS2812_ENABLED=1 -DWS2812_SIZE=1000 -DHUB75_ALLOW=0 -DU2IF_DEBUG_LOG=ON
```

```bash
cmake --build build/pico-log -j "$(sysctl -n hw.ncpu)"
```

Repeat with `-B build/pico -DU2IF_DEBUG_LOG=OFF`. Both must build cleanly.

### Task 4: Ring buffer and stdio driver

**Files:**
- Create: `firmware/source/DebugLog.h`
- Create: `firmware/source/DebugLog.cpp`
- Modify: `firmware/source/main.cpp`

**Step 1: `DebugLog.h`.**

```cpp
#pragma once
#if U2IF_DEBUG_LOG
void debugLogInit();   // registers the stdio driver
void debugLogTask();   // call every main-loop pass
#define U2IF_LOG(...) printf(__VA_ARGS__)
#else
static inline void debugLogInit() {}
static inline void debugLogTask() {}
#define U2IF_LOG(...) do {} while (0)
#endif
```

**Step 2: `DebugLog.cpp`.**
- A 4 KB ring buffer. When full, drop new bytes and count them.
- A `stdio_driver_t` whose `out_chars` copies into the ring buffer and never touches USB (so it is safe from any main-loop context). Register it with `stdio_set_driver_enabled(&driver, true)` in `debugLogInit()`.
- `debugLogTask()`:
  - If `!tud_cdc_n_connected(1)`, return. Bytes wait in the buffer (and drop when full) until a terminal opens the port with DTR set.
  - If bytes were dropped, first write `"\r\n[log: dropped N bytes]\r\n"` and reset the count.
  - Write `min(buffered, tud_cdc_n_write_available(1))` bytes with `tud_cdc_n_write(1, …)`, then `tud_cdc_n_write_flush(1)`.
  - Read and discard anything the host typed: `tud_cdc_n_read_flush(1)`.

**Step 3: `main.cpp`.**
- Call `debugLogInit()` once before `tusb_init()`.
- Call `debugLogTask()` in the `while (1)` loop right after `tud_task()`.
- In `tud_cdc_line_state_cb` and `tud_cdc_rx_cb`, keep the existing behaviour for `itf == 0` only. Nothing there today depends on `itf`, but make it explicit so log-port activity can't affect the data stream.
- `StreamedInterface.cpp` uses the single-instance `tud_cdc_*` calls, which target instance 0. Leave them; that's still the data port.

**Step 4:** Print a banner on boot: firmware version, `BOARD`, and which interfaces are enabled.

### Task 5: Host libraries must pick the data port

**Files:**
- Modify: `source/machine/helper.py` (`find_serial_port`)
- Blinka (separate PR): `src/adafruit_blinka/microcontroller/rp2040_u2if/rp2040_u2if.py` around the `serial.tools.list_ports.comports()` loop

Both currently return the **first** port matching VID/PID. With two CDC ports that's a coin toss.

**Step 1:** Use the Task 1 output plus the same command on the new firmware to see what pyserial reports for each port on macOS (and on Linux if available). Expected differences: `interface` contains the interface string on Linux; on macOS the device names differ by suffix (interface number); `location` ends in `:1.0` vs `:1.3` on Linux.

**Step 2:** Select ports like this:
1. Keep ports matching VID/PID (and serial number when given).
2. Drop any whose `interface` contains `"Debug log"`.
3. If more than one remains, pick the one with the lowest interface number (parsed from `location`), else the lowest device name.

**Step 3:** Add `find_debug_log_port(vid, pid, serial=None)` to `helper.py`, the mirror image, so users can find the log port by script.

**Step 4:** Run an example that streams over CDC (`examples/ws2812b_led.py`) against firmware built with the log port, 10 times. Expected: every run works (proves the right port is chosen).

### Task 6 (optional): Log levels

**Files:**
- Modify: `firmware/source/DebugLog.h`, `DebugLog.cpp`

- Macros `U2IF_LOG_ERR`, `U2IF_LOG_INFO`, `U2IF_LOG_TRACE` with a runtime level (default INFO).
- Instead of discarding input on the log port, accept a single digit `0`–`3` followed by newline to set the level.
- TRACE logs every HID command in `processCmd` (`id`, status, interface index). Off by default because it costs time per command.

### Task 7: Instrument and verify on hardware

**Step 1: Add useful logs.**
- Turn the commented `printf`s in `I2cMaster.cpp` and `I2s.cpp` into `U2IF_LOG_TRACE`.
- `U2IF_LOG_ERR` wherever an interface returns `NOK`.
- `U2IF_LOG_INFO` on interface init and deinit (with key settings: baud, pins, frequency).
- Once the UART plan lands: `U2IF_LOG_ERR` when the UART overrun flag is first set.

**Step 2: Watch logs live.** Flash the `U2IF_DEBUG_LOG=ON` build. In one terminal:

```bash
python -m serial.tools.miniterm /dev/cu.usbmodemXXXX 115200
```

Use the port `find_debug_log_port` returns. Expected: the boot banner appears after connecting (it was buffered).

In another terminal:

```bash
PYTHONPATH=source python examples/i2c_scan.py
```

Expected: I2C init and scan messages in the first terminal, and the scan works as before.

**Step 3: No-terminal soak.** With the log port closed, run `examples/ws2812b_led_sprite.py` for 10 minutes. Expected: no stalls; opening the terminal afterwards shows `[log: dropped N bytes]` then live output.

**Step 4: Throughput check.** Time `examples/ws2812b_led_sprite.py` (or the HUB75 example) with `ON` and `OFF` builds. Expected: no measurable slowdown at INFO level.

**Step 5: Default build unchanged.** Flash the `OFF` build. Expected: one CDC port, same as Task 1; the Blinka and host examples work unchanged.

### Task 8: CI, docs, PR

- `firmware/build-all.sh`: keep release images `OFF`. Optionally add one `pico_debug` image built with `ON`.
- `.github/workflows/build_uf2.yml`: add a job that builds the `ON` variant so it can't rot.
- `firmware/README.md`: a "Watching firmware logs" section with the build flag, how to find the port, and the RAM cost.
- Commit in pieces (build option, descriptors, log driver, host port selection, instrumentation, docs) and open a PR. Mention that turning the log port on by default should wait until Blinka's port selection fix (Task 5) is released.
