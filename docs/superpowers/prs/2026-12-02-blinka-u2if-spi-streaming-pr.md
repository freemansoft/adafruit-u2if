**Title:** Stream large SPI writes over the u2if USB serial port

**Repo:** adafruit/Adafruit_Blinka, `--head freemansoft:u2if-spi-streaming`

```markdown
The u2if firmware can take large SPI writes over its USB serial (CDC) port instead of 61-byte HID reports. The driver already defines `SPI0_WRITE_FROM_UART` and `SPI1_WRITE_FROM_UART` but never used them. This PR uses them for SPI writes over 192 bytes, the same threshold u2if's own Python library uses.

This doesn't depend on any other PR. The stream commands are already in the current u2if release (v0.6.0), so it works with the release UF2 as-is. adafruit/u2if#23 (pico-sdk 2.2.0) makes the firmware's serial port about 3x faster, which makes this faster still, but it isn't required.

A full 240x240 RGB565 frame (115,200 bytes) at 24 MHz goes from about 4 s to 0.43 s on the release firmware, or 0.15 s with #23.

Writes of 192 bytes or less, reads, I2C and NeoPixel are unchanged. If pyserial isn't installed or the serial port can't be opened, it warns once and keeps using HID.

`busio.SPI.write()` at 24 MHz on a Raspberry Pi Pico, median of 3:

| Bytes   | main (HID) | This PR, v0.6.0 UF2 | This PR, u2if#23 build |
| ------: | ---------: | ------------------: | ---------------------: |
| 192     | 8.0 ms     | 8.0 ms              | 8.0 ms                 |
| 1,024   | 34.0 ms    | 7.0 ms              | 4.0 ms                 |
| 8,000   | 274 ms     | 33 ms               | 13 ms                  |
| 115,200 | 4,022 ms   | 432 ms (9x)         | 147 ms (28x)           |

main's HID timings are the same on both firmwares, within a few percent.

A failed streamed write raises, and the program has to be restarted, the same as NeoPixel today. On Linux, ModemManager can probe the serial port and corrupt a write. This udev rule stops it:

    ATTRS{idVendor}=="cafe", ATTRS{idProduct}=="4005", ENV{ID_MM_DEVICE_IGNORE}="1"

Tested on a Pico on a Pimoroni Pico Explorer Base, on macOS, with both the v0.6.0 release UF2 and the #23 build:
- new unit tests, added to CI's test list;
- drawing to the board's ST7789;
- the fallback with pyserial uninstalled;
- a forced failed write;
- NeoPixel writes alternating with streamed SPI writes.

Not tested on Linux or Windows, on an Adafruit RP2040 board, or with an I2C device.
```
