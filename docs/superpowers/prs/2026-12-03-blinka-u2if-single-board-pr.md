**Title:** u2if: fail if more than one u2if board is plugged in

**Repo:** adafruit/Adafruit_Blinka, `--head freemansoft:u2if-single-board`

**Relation to #1167 (SPI streaming):** merges cleanly with it in either order (checked 2026-12-03). With only one board allowed, #1167's first-match serial port is always the right one, so no follow-up change is needed there.

```markdown
With two u2if boards plugged in, Blinka opens the first u2if HID device it finds and, for NeoPixel data, the first matching serial port. With boards of different types, the board type also depends on which board the system lists first. Both changed from run to run in testing, and the HID device and serial port were often on different boards, so NeoPixel data went to the wrong one.

Blinka only uses one u2if board at a time, so this PR makes `open()` fail when more than one is plugged in. The error lists each board with its type, USB ID and serial number. Boards of different types are counted too. The USB IDs are in a table in `rp2040_u2if.py`, and a unit test checks it against the `_u2if_open_hid()` calls in `board/*_u2if.py`, so a new board module can't be missed. With one board, nothing changes.

Tested on macOS with three u2if boards plugged in: two Raspberry Pi Picos (one on a Pimoroni Pico Explorer Base) and a KB2040.

On main, `import board` 8 times:
- the board type was `KB2040_U2IF` 3 times and `PICO_U2IF` 5 times, depending on which board the system listed first;
- in 3 of the 5 Pico runs, the HID device and the NeoPixel serial port were on different Picos.

With this PR, `import board` raised this error every time, listing all three boards:

    RuntimeError: Found 3 u2if boards. Blinka can only use one, so unplug the others:
      PICO_U2IF (cafe:4005), serial number 0xE6616407E353672D
      KB2040_U2IF (239a:0105), serial number 0xDF63C85747231D25
      PICO_U2IF (cafe:4005), serial number 0xE660D05113227730

With only the KB2040 plugged in, `import board` opened it as before, and GPIO, an SPI write and the onboard NeoPixel worked.

New unit tests, added to CI's test list.

Not tested on Linux or Windows.
```
