**Title:** u2if: choose by serial number when boards share a USB ID

**Repo:** adafruit/Adafruit_Blinka, `--head freemansoft:u2if-single-board` (`d4838d3`; PR adafruit/Adafruit_Blinka#1168)

**Relation to #1167 (SPI streaming):** merges cleanly in either order (checked 2026-12-03). But #1167's `_open_serial()` picks the first serial port with the USB ID. With a board chosen by `BLINKA_U2IF_SERIAL_NUMBER`, streamed SPI writes could then go to the other board. Whichever PR merges second should add the same serial-number check to `_open_serial()` that this PR adds to `neopixel_write()`.

```markdown
With two u2if boards of the same type plugged in, Blinka opens the first HID device with that USB ID and, separately, the first USB serial (CDC) port with that USB ID. The HID device and the CDC port can be on different boards, so commands go to one board and NeoPixel data to the other. Even when they're on the same board, you have no control over which board Blinka uses: it's whichever the system lists first, and that changes between runs.

## This change

This PR adds `BLINKA_U2IF_SERIAL_NUMBER`. When more than one board with the USB ID being opened is plugged in:
- if it's set, Blinka opens the board with that serial number (case and a leading `0x` don't matter). The reopen after the startup reset and the NeoPixel serial port use the same serial number, so everything stays on that board;
- if it isn't set, or no board has that serial number, Blinka raises an error listing the boards:

      RuntimeError: Found 2 u2if boards with USB ID cafe:4005. Set BLINKA_U2IF_SERIAL_NUMBER to the serial number of the one to use:
        U2IF, serial number 0xE6616407E353672D
        U2IF, serial number 0xE660D05113227730

No serial number value is required if there is only one board with the found USB ID. This is the same behavior as before this change.

## Still broken

With different board types plugged in, which type Blinka uses depends on which u2if device the system lists first, and that changes between runs. Only boards of that type are checked against the variable. With two Picos and a KB2040 and the variable naming a Pico, one run opens that Pico and the next raises an error because the KB2040 was picked and it didn't have the requested serial number. Blinka can't fix this on its own: platformdetect chooses the board module before `open()` runs, and the u2if USB IDs exist in platformdetect only inside its detection code (`chip.py` and `_rp2040_u2if_id()` in `board.py`), not as a list Blinka could use. Copying them into Blinka would let the two drift apart. Fixing it needs platformdetect to count all u2if devices before it chooses.

## Tested on macOS with two Picos and a KB2040

- main: the HID device and serial port were on different Picos in 3 of 5 runs that loaded the Pico board.
- Pico board, variable unset: the error above.
- Pico board, variable set to each Pico (including lower case without `0x`): that board was opened, was still the board after the reset, and its own serial port was used. A streamed SPI write through that port completed, which only happens when HID and serial port are on the same board.
- Unknown serial number: an error listing both Picos.
- KB2040 board, variable set to it: the onboard NeoPixel worked.
- Variable naming a Pico, no `BLINKA_FORCEBOARD`: 3 runs opened that Pico; 1 picked the KB2040 and raised the error.
- New unit tests, added to CI's test list.

## Workaround for mixed board types

Set `BLINKA_FORCEBOARD` to the board ID of the type you want, from platformdetect's `constants/boards.py` (for example `PICO_U2IF` or `KB2040_U2IF`). platformdetect then skips detection and Blinka loads that board's module, so the type no longer depends on which board the system lists first. Combined with this PR:

    BLINKA_U2IF=1 BLINKA_FORCEBOARD=PICO_U2IF BLINKA_U2IF_SERIAL_NUMBER=0xE660D05113227730 python3 my_script.py

always opens that Pico, even with a KB2040 plugged in. platformdetect doesn't check the forced value against the hardware, so forcing a type that isn't plugged in fails later, when Blinka opens the board.
```
