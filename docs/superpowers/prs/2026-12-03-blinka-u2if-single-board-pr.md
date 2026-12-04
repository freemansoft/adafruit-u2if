**Title:** u2if: fail if more than one board of the same USB ID is plugged in

**Repo:** adafruit/Adafruit_Blinka, `--head freemansoft:u2if-single-board` (pushed 2026-12-03, `f553cae`)

**Relation to #1167 (SPI streaming):** merges cleanly with it in either order (checked 2026-12-03). With only one board of the USB ID allowed, #1167's first-match serial port is always the right one, so no follow-up change is needed there.

```markdown
With two u2if boards of the same type plugged in, Blinka opens the first HID device with that USB ID and, separately, the first USB serial (CDC) port with that USB ID. The HID device and the CDC port can be on different boards, so commands go to one board and NeoPixel data to the other. Even when they're on the same board, you have no control over which board Blinka uses: it's whichever the system lists first, and that changes between runs.

This makes `open()` raise an error when more than one board with the USB ID it's opening is plugged in. The error lists each board's product name and serial number:

    RuntimeError: Found 2 u2if boards with USB ID cafe:4005. Blinka can only use one, so unplug the others:
      U2IF, serial number 0xE660D05113227730
      U2IF, serial number 0xE6616407E353672D

With one board of that USB ID, nothing changes, even if boards of other types are plugged in.

Still broken: with different board types plugged in, which type Blinka uses depends on which u2if device the system lists first, and that changes between runs. With two Picos and a KB2040, one run raises this error and the next opens the KB2040. Blinka can't fix this on its own. platformdetect chooses the board module before `open()` runs, and the list of u2if USB IDs lives in platformdetect (`chip.py` and `_rp2040_u2if_id()` in `board.py`). Copying that list into Blinka would let the two drift apart. Failing every time needs platformdetect to count all u2if devices before it chooses.

Tested on macOS with two Picos and a KB2040:
- main: the HID device and serial port were on different Picos in 3 of 5 runs that loaded the Pico board.
- This PR: runs that loaded the Pico board raised the error; runs that loaded the KB2040 opened it normally.
- KB2040 alone: GPIO, SPI and the onboard NeoPixel work.
- New unit tests, added to CI's test list.
```
