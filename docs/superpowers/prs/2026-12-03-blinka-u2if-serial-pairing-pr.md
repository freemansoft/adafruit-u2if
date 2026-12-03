**Title:** u2if: open the serial port on the same board as the HID device

**Repo:** adafruit/Adafruit_Blinka, `--head freemansoft:u2if-serial-pairing`

**Relation to #1167 (SPI streaming):** the two branches merge cleanly in either order, and CI's test list passes on the merged result (checked 2026-12-03). But #1167's `_open_serial()` still picks the first port by VID/PID, so streamed SPI writes aren't paired. Whichever PR merges second should make `_open_serial()` call `_find_serial_port()`. If #1167 merges first, rebase this branch and add that here, with a test.

Possible sentence for the PR body: "adafruit/Adafruit_Blinka#1167 adds a second use of the serial port for SPI writes. Whichever of the two merges second will switch it to `_find_serial_port()`."

```markdown
The u2if driver talks to a board over two USB interfaces: HID for commands and a USB serial port for NeoPixel data. Each was opened as the first device with a matching VID/PID. With two boards of the same type plugged in, the two could be on different boards, so NeoPixel data went to the wrong one. The reopen after the startup reset could also pick the other board.

This PR reads the HID device's USB serial number after opening, reopens with it after the reset, and opens the serial port with the same serial number. u2if's own Python library pairs them the same way (`helper.find_serial_port(vid, pid, serial)`).

With one board, nothing changes. If the HID device has no serial number, or the serial port doesn't report one, a single board is still used as before. With two boards and no match, `neopixel_write()` raises "Could not find Pico com port." instead of using the wrong port.

This doesn't add a way to choose which board Blinka opens. That's still the first HID match, and with two boards it changed from run to run in testing.

Tested on macOS with two Raspberry Pi Picos running the v0.6.0 release UF2, one on a Pimoroni Pico Explorer Base:
- For each board and each serial port, I sent a streamed SPI write (`SPI0_WRITE_FROM_UART`) announced over that board's HID. It completed only on the port reporting the board's own serial number, and timed out on the other.
- I ran `open()` six times on each version. On main, the serial port was on the other board every time: the board that was just reset moves in the port list. With this PR, the HID device and the serial port were on the same board every time.
- New unit tests, added to CI's test list, including two boards listed in either order.

Not tested on Linux or Windows.
```
