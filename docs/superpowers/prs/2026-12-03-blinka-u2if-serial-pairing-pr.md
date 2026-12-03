**Title:** u2if: open the serial port on the same board as the HID device

**Repo:** adafruit/Adafruit_Blinka, `--head freemansoft:u2if-serial-pairing`

**Note for the streaming PR:** once this merges, `_open_serial()` on `u2if-spi-streaming` should call `_find_serial_port()` instead of its own `comports()` loop. Rebase and resolve the small conflict in `neopixel_write()`.

```markdown
The u2if driver talks to a board over two USB interfaces: HID for commands and a USB serial port for NeoPixel data. Each was opened as the first device with a matching VID/PID. With two boards of the same type plugged in, the two could be on different boards, so NeoPixel data went to the wrong one. The reopen after the startup reset could also pick the other board.

This PR reads the HID device's USB serial number after opening, reopens with it after the reset, and opens the serial port with the same serial number. u2if's own Python library pairs them the same way (`helper.find_serial_port(vid, pid, serial)`).

With one board, nothing changes. If the HID device has no serial number, or the serial port doesn't report one, a single board is still used as before. With two boards and no match, `neopixel_write()` raises "Could not find Pico com port." instead of using the wrong port.

This doesn't add a way to choose which board Blinka opens; that's still the first HID match.

Tested on a Raspberry Pi Pico on a Pimoroni Pico Explorer Base, on macOS, with the v0.6.0 release UF2:
- new unit tests, added to CI's test list, including two boards listed in either order;
- opening the board (with the reset) and finding its serial port.

Not tested with two boards plugged in, or on Linux or Windows.
```
