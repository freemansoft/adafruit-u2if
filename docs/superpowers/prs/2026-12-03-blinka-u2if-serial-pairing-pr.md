**Title:** u2if: choose the board by USB serial number

**Repo:** adafruit/Adafruit_Blinka, `--head freemansoft:u2if-serial-pairing`

**Relation to #1167 (SPI streaming):** the two branches merge cleanly in either order (checked 2026-12-03). But #1167's `_open_serial()` still picks the first port by VID/PID, so streamed SPI writes aren't paired. Whichever PR merges second should make `_open_serial()` call `_find_serial_port()`. If #1167 merges first, rebase this branch and add that here, with a test.

Possible sentence for the PR body: "adafruit/Adafruit_Blinka#1167 adds a second use of the serial port for SPI writes. Whichever of the two merges second will switch it to `_find_serial_port()`."

**Board types:** Blinka now counts every u2if board type, using a table of the 12 USB IDs in `rp2040_u2if.py`. A unit test checks that table against the `_u2if_open_hid()` calls in `board/*_u2if.py`. platformdetect still picks the board type from the first u2if device, so when the variable names a board of another type, the error says which `BLINKA_FORCEBOARD` value to set. Making platformdetect follow the variable would be a separate platformdetect PR.

```markdown
The u2if driver talks to a board over two USB interfaces: HID for commands and a USB serial port for NeoPixel data. Each was opened as the first device with a matching VID/PID. With two boards plugged in, the two could be on different boards, and which board Blinka used changed from run to run. With two different board types, the type came from whichever board was listed first.

This PR adds `BLINKA_U2IF_SERIAL_NUMBER`, and makes `open()` choose the board explicitly. It counts every u2if board plugged in, of any type:
- **One board:** it's opened, as before. The variable isn't needed.
- **More than one:** the board with the serial number in `BLINKA_U2IF_SERIAL_NUMBER` is opened. If the variable isn't set, Blinka raises an error listing the boards it found, for example:
  `RuntimeError: Found more than one u2if board: 0xE6616407E353672D PICO_U2IF (cafe:4005), 0xE660D05113227730 PICO_U2IF (cafe:4005). Set BLINKA_U2IF_SERIAL_NUMBER to the serial number of the one to use.`
- **The variable is set but no board has that serial number:** an error that lists the boards found. This also applies with one board.
- **The variable names a board of a different type than the one detected:** an error that says which `BLINKA_FORCEBOARD` value to set as well, since the board type is chosen before the driver opens the board.

The value is compared without regard to case or a leading `0x`, so `E660D05113227730` and `0xE660D05113227730` both work.

The board is then held by its serial number:
- the reopen after the startup reset uses it, so it can't switch boards;
- the serial port for NeoPixel data must have the same serial number as the HID device. With one board, a port or HID device that doesn't report a serial number is still accepted.

u2if's own Python library pairs the HID device and serial port the same way (`helper.find_serial_port(vid, pid, serial)`).

Tested on macOS with two Raspberry Pi Picos, one on a Pimoroni Pico Explorer Base, both reporting USB ID `cafe:4005`:
- `import board` with no variable raised the error above, listing both boards.
- With the variable set to each board (including lower case without `0x`), Blinka opened that board, the HID device was still that board after the reset, and the serial port chosen had the same serial number. A streamed SPI write announced over HID and sent on that port completed, which only happens when both are on the same board.
- With an unknown serial number, it raised the error listing both boards.
- On main, the serial port was on the other board in 6 of 6 runs.
- New unit tests, added to CI's test list. These also cover two different board types, which I couldn't test with hardware.

Not tested on Linux or Windows, or with two different u2if board types on real hardware.
```
