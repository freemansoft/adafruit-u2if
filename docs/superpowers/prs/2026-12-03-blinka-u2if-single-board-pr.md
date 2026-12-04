**Title:** u2if: fail if more than one u2if board is plugged in

**Repo:** adafruit/Adafruit_Blinka, `--head freemansoft:u2if-single-board`

**Relation to #1167 (SPI streaming):** merges cleanly with it in either order (checked 2026-12-03). With only one board allowed, #1167's first-match serial port is always the right one, so no follow-up change is needed there.

```markdown
With two u2if boards plugged in, Blinka opens the first u2if HID device it finds and, for NeoPixel data, the first matching serial port. Which board comes first changed from run to run in testing, and the HID device and serial port were often on different boards, so NeoPixel data went to the wrong one.

Blinka only uses one u2if board at a time, so this PR makes `open()` fail when more than one is plugged in. The error lists each board with its type, USB ID and serial number:

    RuntimeError: Found 2 u2if boards. Blinka can only use one, so unplug the others:
      PICO_U2IF (cafe:4005), serial number 0xE660D05113227730
      PICO_U2IF (cafe:4005), serial number 0xE6616407E353672D

Boards of different types are counted too. The USB IDs are in a table in `rp2040_u2if.py`, and a unit test checks it against the `_u2if_open_hid()` calls in `board/*_u2if.py`, so a new board module can't be missed. With one board, nothing changes.

Tested on macOS with two Raspberry Pi Picos, one on a Pimoroni Pico Explorer Base:
- `import board` raised the error above.
- On main, with both plugged in, the serial port was on the other board in 6 of 6 runs.
- New unit tests, added to CI's test list, including two board types.

Not tested on Linux or Windows, with two different board types on real hardware, or with one board after this change.
```
