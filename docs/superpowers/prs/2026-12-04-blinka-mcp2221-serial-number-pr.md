**Title:** mcp2221: choose by serial number when more than one is plugged in

**Repo:** adafruit/Adafruit_Blinka, `--head freemansoft:mcp2221-serial-number` (`14c5fd9`, pushed to the fork 2026-12-04; no PR yet)

**Relation to #1167 and #1168:** merges cleanly with both (checked 2026-12-04). No other open PR touches the MCP2221 driver.

```markdown
With more than one MCP2221 plugged in, Blinka opens the first one the system lists, and you have no control over which board that is. It can change between runs. Blinka also resets the board at startup and then reopens the first MCP2221 again, which can be a different board from the one it reset.

## This change

This PR adds `BLINKA_MCP2221_SERIAL_NUMBER`. When it's set, Blinka opens the MCP2221 with that USB serial number (case and surrounding spaces don't matter), and the reopen after the startup reset uses the same serial number. Blinka raises an error listing the boards when:
- more than one MCP2221 is plugged in and the variable isn't set;
- no board has that serial number;
- more than one board has that serial number.

      RuntimeError: BLINKA_MCP2221_SERIAL_NUMBER is NOT-A-SERIAL, but no MCP2221 board has that serial number. Found:
        MCP2221, serial number (none)
      A board with no serial number needs USB serial number reporting turned on first: set bit 7 of chip settings byte 0 in its flash, with Microchip's MCP2221 Utility or by sending the chip's Write Flash Data command (0xB1) over HID.

No serial number value is required if there is only one MCP2221 plugged in. This is the same behavior as before this change.

## Boards need serial number reporting turned on

An MCP2221 only reports a USB serial number when serial number enumeration is turned on in its flash chip settings (bit 7 of chip settings byte 0, "CDC Serial Number Enumeration Enable"). It was off on the board I tested, which reported no serial number at all, so until it's turned on this variable can't tell boards apart, and the error says so when it lists a board with no serial number. It can be turned on with Microchip's MCP2221 Utility, or over HID with hidapi: read the chip settings (Read Flash Data, `0xB0 0x00`), write them back with bit 7 of the first byte set (Write Flash Data, `0xB1 0x00`), and reset the chip so it re-enumerates. For testing I used the HID commands; I didn't try the utility. The serial number it reports comes from flash too, and I couldn't check whether boards ship with different ones.

## Tested on macOS with one MCP2221

- Serial number reporting off, as the board came: variable unset opened the board as before; an unknown serial number raised the error, listing the board with serial number "(none)" and the line about turning reporting on.
- Serial number reporting turned on (the board reports 0003605135): variable unset opened the board as before; set to 0003605135, and to it in lower case with spaces, opened the board, and it was still the open board after the startup reset; an unknown serial number raised the error, listing the board's serial number. Reporting was turned back off afterward.
- More than one board: covered only by the new unit tests.
- New unit tests, added to CI's test list. The fake `hid` module in the existing MCP2221 tests needed an `enumerate()` that returns no boards.
```
