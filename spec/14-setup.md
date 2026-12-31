# 14. Setup mode (draft)

Status: **draft.** Implemented in the nRF52811 firmware 0240 and coordinator 2.4.0: known types with an erased
infopage, types nobody knows set up by hand (the display block), the label block, and SETUP_REPORT. PROBE, BLINK and
WATCH_PINS are in the nRF52811 firmware 0245, and the coordinator uses them, and shares what was found, from 2.6.0. Not built: EPD_TRY and BUSY_TIMING. Details may still change.

Some tags can't describe themselves: a Solum M3 (nRF52811) whose infopage (UICR `CUSTOMER`, 128 bytes) was erased
by a full chip erase, or a tag type the firmware does not know yet. Such a tag has no working screen, so it can't show
a pairing code. **Setup mode** lets the coordinator walk the user through finding out what the tag is, step by step,
and write a working infopage.

## When a tag enters setup mode

The universal firmware enters setup mode, instead of normal operation, when its infopage is empty or invalid, or valid
but of a type it does not recognize. It leaves setup mode only by rebooting with a recognized infopage. A tag in setup
mode:

- uses a random MAC `0000 5354 xxxx xxxx` (shown order; `SETUP_MAC_PREFIX`), kept until setup ends (a reboot resumes the same session);
- sends JOIN_REQ with flags bit 1 (SETUP) and hwType 0;
- checks in every 3 s once it has joined (power use does not matter during setup);
- if it has an LED: shows the **setup cadence** for as long as it is in setup mode: two short white flashes every
  5 s (on LED-less tags nothing shows that it is alive; the coordinator's list of setup tags heard does).

## Pairing

A tag in setup mode has no code to show, so it pairs with a **fixed, public** setup code, `setupsetupsetup`: `Ks = KDF(setupCode,
tagMac)`, with the KDF of [2](02-security.md) and key id 3. The code is not a secret; what protects the network is that
the coordinator answers a setup JOIN_REQ only while all three hold:

1. the pairing window is open;
2. the user started *Set up a tag* (at most 10 minutes, one tag at a time);
3. the user picked this tag's MAC from the list of setup tags heard.

After JOIN_ACCEPT (key id 3) the tag gets an ordinary random Ka; a normal tag never accepts key id 3. Someone who
records the JOIN_ACCEPT can derive Ka for that session; that is why the infopage is written only on an explicit
commit, and why the tag pairs again with a random on-screen code when setup ends.

What protects the network is the user-armed window and its rate: the coordinator **accepts at most one new setup tag
every 5 minutes**, and a setup session it doesn't hear from for 10 minutes is forgotten (TAG_DEL at every AP). So
forged setup tags can't fill the APs' key tables or the coordinator's tag list; the worst they can do is take the one
slot the user opened.

## Command SETUP (16)

`op step args`, one step at a time; `step` is a counter the coordinator chooses, echoed in the report. The tag reports
its progress in CHECKIN TLV 0B (`op step state progress err`; state 0 busy, 1 done, 2 failed; err below) when it
changes, and its measurements in identify TLV 14 (a list of sub-TLVs, sent again after each step). The work of a step
(drawing, writing) runs after the check-in that brought it; a step that reboots (INFO_SELFTEST, ABORT) waits for one
more answered check-in first, which acknowledges the command.

Identify TLV 14 SETUP_REPORT, in every identify of a tag in setup mode, holds sub-TLVs (`type len value`):

| sub | name | value |
|---|---|---|
| 01 | STOCK | the infopage's first 32 bytes as they are (not as staged): the factory part, or erased |
| 02 | USED | 1 byte: bit n set = the 16 bytes at n×16 are not all erased |
| 03 | BUSY | after PROBE: `pulls first settled ms(2)`: pulls bit0 the level with the pull-up, bit1 with the pull-down; then after a reset pulse the level BUSY starts at, the level it settles at, and when it last changed. A line that follows both pulls floats (no panel answers); SSD16xx-style controllers settle low, UC-style ones high |
| 04 | HW | `flashId(3) flashKB(2) nfc`: the external flash's JEDEC id and size, the NFC chip's I2C address (0: none) |
| 05 | PINS | after WATCH_PINS: `mask(4)`, bit n = pin n changed while the user pressed the buttons |

A tag with a factory infopage of a type its firmware doesn't know keeps that part: the coordinator stages it as it
is (the commit leaves equal words alone) and only adds the display block, and the label block where it is erased. It
can also take resolution, colours, buttons and the controller byte from it as the first guesses, and check that the
MAC the user typed from the label has the same id bytes.

Errors: 1 bad arguments, 2 the infopage is not blank and differs, 3 CRC mismatch, 4 the write did not verify, 5 the
display did not refresh, 6 nothing staged, 7 unknown op, 8 the infopage does not describe a known display.

| op | name | args | what the tag does |
|---|---|---|---|
| 01 | PROBE | | measure the display's BUSY line (sub-TLV 03); the coordinator orders the drivers by it |
| 02 | EPD_TRY | driver-specific | drive the display with the given driver and settings |
| 03 | TEST_CARD | pattern | draw a test card (numbered corners, border, arrow up, colour bars, resolution) |
| 04 | BLINK | `colours ms count` | flash the LED (colours bit0 red, 1 green, 2 blue; on for ms × 4; count times), for the user to confirm |
| 05 | BUSY_TIMING | sequence | time the display's BUSY line over a reset, power-on or refresh |
| 06 | WATCH_PINS | `seconds` | watch the tag's button pins (with pull-ups) that long; the pins that changed in sub-TLV 05 |
| 07 | INFO_STAGE | offset data | stage infopage bytes in RAM (the staged copy starts erased: FF) |
| 08 | INFO_COMMIT | crc32 | write the staged infopage (CRC-32 of its 128 bytes, little endian) |
| 09 | INFO_SELFTEST | | reboot, read the real infopage, draw the test card |
| 0A | ABORT | | leave setup mode (writes nothing more): the session key goes, a normal start follows |

The tag only measures and acts; the coordinator decides. The tag never drives a pin that is not on its board's known
list, and never touches debug, reset or clock pins.

## Writing the infopage

- A word staged as erased (`FFFFFFFF`) is one the template does not know: it stays as it is. Every other word is
  written only where the infopage is erased, or must already hold the value; an infopage that differs is refused
  (the user erases it with a programmer). The templates (known infopages of each type) cover the first 32 bytes.
- Debug access is left unlocked (APPROTECT disabled where the chip revision needs it written).
- The reset pin is set as on a stock tag (nRF52811: PSELRESET = P0.21), where it is erased. Infopage bytes beyond what
  the templates know (0x20-0x33 are 00 on real M3s) are not written: nothing reads them yet.
- The MAC comes from the label on the tag: 12 hex digits, shown by OEPL with `0000` in front. The last digit is a
  check digit (XOR of the other nibbles); the three digits before it are the stock tag type, and the coordinator uses
  them as the first hint for the tag type (a newer revision of a tag may use another number).

## The OEPL2 blocks in the infopage (nRF52811)

Two blocks in UICR `CUSTOMER`, in bytes that are erased on every stock M3, each write-once on its own:

| at | bytes | content |
|---|---|---|
| 0x50 | 16 | **display block**: `'O' 'D' 01 crc8` then controller byte, driver (low 4 bits; 0 = by the controller byte) and colours (high 4 bits: 0 BW, 1 BWR, 2 BWY, 3 BWRY), xres(2), yres(2), hwType, geometry (bit 0 draw direction right, bit 1 mirror V, bit 2 mirror H, bits 4-5 quarter turns from picture to display memory), x offset, y offset, MAC suffix(2) |
| 0x60 | 32 | **label block**: `'O' 'L' 01 crc8` then the model code printed on the label (10 ASCII, e.g. `EL075H3BRA`), a short type name (16 ASCII, e.g. `M3 Lite 6.8`), FF FF |

crc8: polynomial 0x07, initial value 0, over the bytes after the header. A valid display block describes the
display in place of the stock fields: that is how a type the firmware does not know works with the firmware the tag
already has. hwType 0xEF means "no OEPL type of its own": coordinators draw from what the identify packet says.

The tag reports the label block in identify TLV 15 MODEL (`model 00 typeName`), and while it looks for a coordinator
in its JOIN_REQ: flags bit 2 MODEL, then the 10 bytes of the model code. That is a hardware fact, sent in the clear;
anything the user named the tag never is.

## Command LABEL (17)

Feature bit 12. In normal operation, `op step args` with the ops INFO_STAGE (an offset in the label block) and
INFO_COMMIT (CRC-32 of the 128 staged bytes): the tag writes the label block only (erased words, or words that
already hold the value; refused on a low battery) and sends a new identify. Results as for SETUP, in CHECKIN TLV 0B.
A coordinator lets a user add the model code from the label to a tag that recognised itself from its stock
infopage, for instance while pairing it.

## Ending setup

After a successful self-test the coordinator forgets the setup session (TAG_DEL at every AP), the tag drops its setup
key and reboots into normal operation with its real MAC, unpaired, and pairs like any other tag with its on-screen code.

## Unknown tag types

A type the firmware doesn't know works with the firmware the tag already has. As built (coordinator 2.4.0):

1. **The user enters what they know:** colours, and the resolution or the visible size in mm (the coordinator then
   ranks the known panel resolutions with that aspect ratio at 90 to 200 dpi), buttons, LED, and optionally the model
   code from the label and a type name (the label block). A tag with a factory infopage (SETUP_REPORT) fills these in
   itself, and its controller byte puts the matching driver first.
2. **The tag tries a driver and a size** (INFO_STAGE of a display block, then TEST_CARD) and the user says what it
   shows: nothing, noise, stripes or repeated parts, half the screen, or the test card in any shape. Noise or stripes
   first try the other drawing direction (a panel drawn sideways never shows a turned card), then stripes the next
   size and noise the next driver; half the screen the two-controller driver. A driver that can't refresh the panel
   at all (error 5) moves on by itself.
3. **The ruler card** (TEST_CARD pattern 1: a tick every 10 px, numbered every 100, along the top and down the left)
   gives the size that shows and the offsets; where its corner 1 shows and whether its text is mirrored set the
   mirroring and the drawing direction. The test card again confirms it.
4. **A picture from the coordinator** (IDENTIFY with the staged display, then an image): where its coloured corner
   shows sets the quarter turns the tag reports in its identify layout.
5. **The display block is written** (INFO_COMMIT) with the label block where given, and checked after a restart on it
   (INFO_SELFTEST), as for a known type.

**Measuring** (coordinator 2.6.0, nRF52811 0245; tested on an SSD and a UC panel): when the manual flow starts, the coordinator sends PROBE and puts the
drivers of the kind it measured first (SSD16xx-style or UC-style; a floating BUSY line is reported as "nothing
answers"). In the describe step the user can let the tag watch its button pins (WATCH_PINS) and flash its LED (BLINK).

**Sharing** (coordinator 2.6.0): at the self-test, the coordinator offers a link to a prefilled issue in the
firmware's repository with what was found: the model code, the type digits, the settings and the tries, the factory
infopage without its MAC bytes (00 to 03), the display block without the MAC suffix's low digit, PROBE's reading and
the flash and NFC chips. The user opens it in a browser, adds photos and sends it; the coordinator sends nothing
itself. A later release then knows the type by itself.
