# 14. Setup mode (draft)

Status: **draft, not implemented.** Numbers are reserved in `definitions/oepl2.yaml`; details may still change.

Some tags can't describe themselves: a Solum M3 (nRF52811) whose infopage (UICR `CUSTOMER`, 128 bytes) was erased
by a full chip erase, or a tag type the firmware does not know yet. Such a tag has no working screen, so it can't show
a pairing code. **Setup mode** lets the coordinator walk the user through finding out what the tag is, step by step,
and write a working infopage.

## When a tag enters setup mode

The universal firmware enters setup mode, instead of normal operation, when its infopage is empty or invalid, or valid
but of a type it does not recognize. It leaves setup mode only by rebooting with a recognized infopage. A tag in setup
mode:

- uses a random MAC with a fixed prefix, kept until setup ends (a reboot resumes the same session);
- sends JOIN_REQ with flags bit 1 (SETUP) and hwType 0;
- checks in every 3 s once it has joined (power use does not matter during setup);
- blinks its LED (if it has one) at boot, as a sign of life.

## Pairing

A tag in setup mode has no code to show, so it pairs with a **fixed, public** setup code: `Ks = KDF(setupCode,
tagMac)`, with the KDF of [2](02-security.md) and key id 3. The code is not a secret; what protects the network is that
the coordinator answers a setup JOIN_REQ only while all three hold:

1. the pairing window is open;
2. the user started *Set up a tag* (at most 10 minutes, one tag at a time);
3. the user picked this tag's MAC from the list of setup tags heard.

After JOIN_ACCEPT (key id 3) the tag gets an ordinary random Ka; a normal tag never accepts key id 3. Someone who
records the JOIN_ACCEPT can derive Ka for that session; that is why the infopage is written only on an explicit
commit, and why the tag pairs again with a random on-screen code when setup ends.

## Command SETUP (16)

`op args`, one step at a time; the tag reports its progress in CHECKIN TLV 0B (`op seq state progress err`; state
0 busy, 1 done, 2 failed) and its measurements in identify TLV 14 (a list of sub-TLVs, sent again after each step).

| op | name | args | what the tag does |
|---|---|---|---|
| 01 | PROBE | mask | measure: pin levels with pull-up and pull-down, BUSY behaviour, flash ID, NFC chip, chip revision |
| 02 | EPD_TRY | driver-specific | drive the display with the given driver and settings |
| 03 | TEST_CARD | pattern | draw a test card (numbered corners, border, arrow up, colour bars, resolution) |
| 04 | BLINK | pin colours ms count | flash an LED, for the user to confirm |
| 05 | BUSY_TIMING | sequence | time the display's BUSY line over a reset, power-on or refresh |
| 06 | WATCH_PINS | mask seconds | report pins that change while the user presses the buttons |
| 07 | INFO_STAGE | offset data | stage infopage bytes in RAM |
| 08 | INFO_COMMIT | crc32 | write the staged infopage (only words that are erased, or already hold the value) |
| 09 | INFO_SELFTEST | | reboot, read the real infopage, draw the test card |
| 0A | ABORT | | leave setup mode without writing |

The tag only measures and acts; the coordinator decides. The tag never drives a pin that is not on its board's known
list, and never touches debug, reset or clock pins.

## Writing the infopage

- Only erased words (`FFFFFFFF`) or words that already hold the right value are written; a non-blank infopage that
  differs is refused (the user erases it with a programmer).
- Debug access is left unlocked (APPROTECT disabled where the chip revision needs it written).
- The MAC comes from the label on the tag: 12 hex digits, shown by OEPL with `0000` in front. The last digit is a
  check digit (XOR of the other nibbles); the three digits before it are the stock tag type, and the coordinator uses
  them as the first hint for the tag type (a newer revision of a tag may use another number).

## Ending setup

After a successful self-test the coordinator forgets the setup session (TAG_DEL at every AP), the tag drops its setup
key and reboots into normal operation with its real MAC, unpaired, and pairs like any other tag with its on-screen code.

## Unknown tag types

New tag types are supported by a newer firmware release, not by the infopage alone. When setup found working settings
for a type the firmware does not know (or the tag has a valid infopage of an unknown type), the coordinator offers,
after the user agrees, to open a prefilled issue in the firmware's repository with what was found: the label text, the
infopage (MAC bytes removed), driver and settings, timings and readbacks. Photos are added by the user.
