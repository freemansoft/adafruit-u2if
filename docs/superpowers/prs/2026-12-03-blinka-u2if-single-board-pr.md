**Title:** u2if: fail if more than one board of the same USB ID is plugged in

**Repo:** adafruit/Adafruit_Blinka, `--head freemansoft:u2if-single-board`

**Relation to #1167 (SPI streaming):** merges cleanly with it in either order (checked 2026-12-03). With only one board of the USB ID allowed, #1167's first-match serial port is always the right one, so no follow-up change is needed there.

**Not covered:** with different board types plugged in, platformdetect still picks the type from whichever board is listed first. So with two Picos and a KB2040, some runs fail (Pico picked) and some open the KB2040. Failing consistently belongs in platformdetect, which owns the list of u2if USB IDs.

```markdown
With two u2if boards of the same type plugged in, Blinka opens the first HID device with that USB ID and, for NeoPixel data, the first serial port with that USB ID. Which board comes first changed from run to run in testing, and the HID device and serial port were often on different boards, so NeoPixel data went to the wrong one.

Blinka only uses one u2if board at a time, so this PR makes `open()` fail when more than one board with the USB ID it's opening is plugged in. The error lists each one with its product name and serial number:

    RuntimeError: Found 2 u2if boards with USB ID cafe:4005. Blinka can only use one, so unplug the others:
      U2IF, serial number 0xE660D05113227730
      U2IF, serial number 0xE6616407E353672D

With one board of that USB ID, nothing changes, even if boards of other types are plugged in.

Tested on macOS with two Raspberry Pi Picos (one on a Pimoroni Pico Explorer Base) and a KB2040:
- On main, with all three plugged in, the HID device and the NeoPixel serial port were on different Picos in 3 of 5 runs that loaded the Pico board.
- With this PR and all three plugged in, `import board` 8 times: the 6 runs that loaded the Pico board raised the error above. The 2 that loaded the KB2040 board opened it normally, with the HID device and serial port on the same board.
- With a Pico and a KB2040 plugged in, `import board` worked in 6 of 6 runs. The board type changed between runs (platformdetect's choice), but the HID device and serial port were always on the same board.
- With only the KB2040 plugged in, `import board` opened it as before, and GPIO, an SPI write and the onboard NeoPixel worked.
- New unit tests, added to CI's test list.

Not tested on Linux or Windows.
```
