**Title:** u2if: stream large SPI writes over the USB serial port

**Repo:** adafruit/Adafruit_Blinka, `--head freemansoft:u2if-spi-streaming`

```markdown
## Summary

On u2if boards (Raspberry Pi Pico and the Adafruit RP2040 boards running u2if firmware), SPI writes over 192 bytes now go over the u2if USB serial (CDC) port instead of 61-byte HID reports. A full 240×240 RGB565 frame (115,200 bytes) drops from 4.1 s to 0.15 s at 24 MHz.

The u2if firmware already supports this: `SPI0_WRITE_FROM_UART` / `SPI1_WRITE_FROM_UART` are defined in the driver but weren't used. NeoPixel writes already use the same serial port.

## How it works

- For a write over 192 bytes:
  1. Announce it over HID (`| SPIn_WRITE_FROM_UART | NB_BYTES[4] |`).
  2. Wait for the immediate OK.
  3. Send the bytes over CDC.
  4. Wait for the completion report.
- **Unchanged:** writes of 192 bytes or less, reads, I2C, and NeoPixel.
- **No serial port:** if pyserial isn't installed, or the port can't be found or opened, the driver warns once and uses HID as before.
- **Timeouts:** the announcement reply has 2 s. Completion has 2 s plus twice the expected bus time at the configured baudrate, so slow clocks don't time out. 115,200 bytes at 100 kHz take 11 s and pass.
- **Multiple-of-64 quirk:** a write whose length is a multiple of 64 gets an extra `0x00`, which the firmware discards, as the NeoPixel path already does.

Two commits:
1. The serial helpers.
2. The `spi_write` change, with tests and the CI test-list entry.

## Performance

`busio.SPI.write()` at 24 MHz, median of 3, on a Raspberry Pi Pico with the screen deselected:

|   Bytes |     `main` | This PR | Speed-up |
| ------: | ---------: | ------: | -------: |
|     192 |     8.0 ms |  8.0 ms |  same (HID) |
|     256 |     9.9 ms |  3.0 ms |     3.3× |
|   1,024 |    34.0 ms |  4.0 ms |     8.5× |
|   8,000 |   287.6 ms | 13.0 ms |    22.1× |
|  32,768 | 1,137.3 ms | 45.0 ms |    25.3× |
| 115,200 | 4,114.7 ms | 147.2 ms |   28.0× |

- **Which firmware:** these numbers are on u2if firmware built with pico-sdk 2.2.0 (adafruit/u2if PR pending). Its USB serial throughput is about 3× the v0.6.0 release UF2's.
- **On the release firmware:** u2if's own Python library measured about 9× for a full frame. I haven't measured that through Blinka.

## Things to know

- **Failed writes:** a failed streamed write raises `RuntimeError("SPI write error")`, a serial exception, or `TimeoutError`. The program then needs restarting, as NeoPixel does today. Restarting resets the u2if.
- **Linux, ModemManager:** stop ModemManager from probing the u2if serial port. It can inject bytes into a write. For example, add `/etc/udev/rules.d/56-u2if-modemmanager.rules`:

  ```
  # Raspberry Pi Pico running u2if
  ATTRS{idVendor}=="cafe", ATTRS{idProduct}=="4005", ENV{ID_MM_DEVICE_IGNORE}="1"
  # Adafruit RP2040 boards
  ATTRS{idVendor}=="239a", ENV{ID_MM_DEVICE_IGNORE}="1"
  ```

  Then run `sudo udevadm control --reload-rules && sudo udevadm trigger`.
- **Linux, permissions:** the serial port needs the same permissions NeoPixel already needs (for example, membership of `dialout`). Without them, the driver warns and uses HID.
- **Threads:** like the rest of the u2if driver, this isn't thread-safe. Either keep to one thread, which is the usual case, or hold one lock around every call to a u2if device shared between threads.

## Testing

- **Unit tests:** `tests/test_rp2040_u2if_streaming.py` has 19 tests, using fake HID, serial and clock. They're added to CI's hardware-free list. That list passes locally: 1,619 passed, 4 skipped. pre-commit passes.
- **Hardware:** Raspberry Pi Pico on a Pimoroni Pico Explorer Base, macOS, the u2if pico-sdk 2.2.0 build.
  - The timings above. Frames drawn to the board's ST7789 appeared on the panel, checked by eye.
  - A 192-byte write stayed on HID.
  - 115,200 bytes at 100 kHz completed in 11 s.
  - **pyserial uninstalled:** one warning, then full frames at HID speed (about 4.1 s each).
  - **Forced serial failure after 500 bytes:** the exception reached the caller within 0.04 s. A restarted script streamed normally.
  - **NeoPixel and streamed SPI together:** two 90-second runs, one with each opening the serial port first. Each run did about 380 NeoPixel writes and 380 streamed SPI writes, with no errors. NeoPixel data went to a free pin with no strip attached.
  - `adafruit_rgb_display` 3.14.6 drew correctly, with the board-specific workaround below.
- **Not tested:**
  - Linux or Windows;
  - an Adafruit RP2040 board;
  - a NeoPixel strip;
  - an I2C device (the I2C code is unchanged);
  - timings through Blinka on the v0.6.0 release firmware.

## Note on the test board (separate issues, not caused by this PR)

The Pico Explorer Base wires its LCD's DC line to GP16, which u2if's Pico firmware uses as SPI0 MISO. Every `configure()` takes GP16 back as MISO. So `adafruit_rgb_display` only works if GP16 is taken back as an output after each `configure()`.

While testing that, I found that on u2if `DigitalInOut.switch_to_output(value=True)` leaves the pin low. Its `drive_mode` step calls `Pin.init()` again, and the firmware's `gpio_init()` drives the pin low. I'll raise both separately.

```

Before posting:

- Replace "adafruit/u2if PR pending" with the link to the pico-sdk 2.2.0 PR once it's open.
- If the GP16 and `switch_to_output` issues are filed first, link them from the last section.
