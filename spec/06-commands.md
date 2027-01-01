# 6. Commands

A REPLY carries at most one command: `cmd args...` after `echoCtr(4) interval(2) cmdSeq(2) apRssi apLqi`. Command
bytes are at most 24 (the AP's MAX_CMD); the AP passes them on without looking inside, so a new command needs no AP
change.

| cmd | name | args | |
|-----|------|------|---|
| 0 | NONE | | |
| 1 | IMAGE | `id(4) size(4) type flags [options]` | fetch an image, firmware or NFC content and use it ([8](08-images.md), [10](10-firmware-update.md), [11](11-nfc.md)). Options: refresh modes ([9](09-refresh-modes.md)), only for tags that describe their modes |
| 2 | UNPAIR | | forget the key, show a new code |
| 3 | REBOOT | | |
| 4 | CHANNEL | `ch` | move to this channel (not used by the coordinator: tags follow their AP by scanning) |
| 5 | USE_AP | `apMac(8) channel` | move to another AP |
| 6 | IDENTIFY | | send the identify packet again |
| 7 | SCAN | | scan for a better AP now |
| 8 | SET_MAC | `mac(8)` | use this MAC from now on, keeping the key: stored, then the tag reboots with it. Not all 00, not all FF. The coordinator first registers the new MAC with the same key at the APs |
| 9 | RF_WAKE | `on` | RF wake during sleep on (1) or off (0), stored. The tag reports the result in CHECKIN TLV 04 |
| 10 | REDRAW | `icons [options]` | draw the stored image again, with icons added: `01` no-signal, `02` low battery (on top of those the tag shows anyway). `0` = as normal, which also clears a test redraw. Refresh options when the tag's refresh modes have flags bit0 ([9](09-refresh-modes.md)). Feature REDRAW |
| 11 | MEASURE | | measure the battery now, at rest and with the radio on, then check in again about 1 s later with TLV 10, TLV 08 and the ackSeq. Feature MEASURE |
| 12 | LED | `time(2) flash*n` | an LED pattern, see below. Tags with identify TLV 11 |
| 13 | STORAGE | | storage mode: confirm, forget the key, blank the screen, sleep until the power is removed. See below. Feature STORAGE |
| 15 | DIAG | [seconds(2)] | show the diagnostics screen, see below. Feature DIAG |
| 14 | BOOT_UPDATE | [testHalt] | replace the tag's bootloader with the one its firmware carries. See below. Feature BOOT_UPDATE |
| 16 | SETUP | `op step args` | a setup wizard step, only to a tag in setup mode ([14](14-setup.md)) |
| 17 | LABEL | `op step args` | write the infopage's label block, write-once ([14](14-setup.md#command-label-17)). Feature LABEL |
| 18 | NAME | `name(0-20)` | the tag's own name, see below. Feature NAME |
| 19 | SEGMENTS | `id(4) digits(n) icons(2)` | what a segmented display shows: n = the digits in identify TLV 17; a digit's bit 0..6 = segments a..g (a top, b upper right, c lower right, d bottom, e lower left, f upper left, g middle); icon bit i = the i-th icon of TLV 17. A set bit is black. `id` is reported as on screen (CHECKIN TLV 06, then TLV 12). The tag may keep the content in RAM only: after a boot the coordinator sends it again. Feature SEGMENTS |
| 20 | BATTERY | `type` | the kind of battery the tag runs on, see below. Tags with identify TLV 19 |

## Delivery

`cmdSeq` identifies a command.
- **Acknowledgement:** CHECKIN TLV 14 (`ackSeq`) is the last command the tag carried out. The AP and the coordinator
  drop a command once it is acknowledged, so a REPLY that got lost on air costs nothing: the next check-in gets the
  command again.
- **Once only:** a tag MUST NOT carry out the same `cmdSeq` twice (except IMAGE, which is idempotent: an image already
  on screen is just acknowledged).
- **REBOOT, UNPAIR and SET_MAC** can't be acknowledged across the tag's reset, so the AP drops them once sent.
- **STORAGE** is acknowledged before the tag acts on it (see below): the coordinator forgets the tag at that
  acknowledgement.
- **IMAGE** stays until the tag reports the new image id (TLV 06 or 12), or for firmware until it acknowledges or
  reports the new version.
- **One at a time:** the coordinator keeps a queue per tag and gives the APs only its head.

## LED patterns

A tag with an LED it can drive says so in identify TLV 11 (`colours maxOn maxFlashes`); command 12 sets a pattern.

`time(2) flash*n`, with n = 0..maxFlashes and 3 bytes per flash. The longest pattern (7 flashes) is exactly the 24
command bytes an AP passes.
- **time:** bits 0–14 = how long the pattern repeats, in units of 10 s (`7FFF` = until told otherwise); bit 15 = a
  button press, or a phone held to the NFC area, ends it. n = 0 or time = 0: the LED off.
- **flash:** byte 0 = `red << 4 | green`, byte 1 = `blue << 4 | on`, byte 2 = the pause after this flash.
  - red, green, blue: levels 0..15 as the eye sees them (the top 4 bits of an sRGB value; the tag applies the gamma).
  - on: 1..15 ms (at most the tag's maxOn). A flash with on = 0, or with all levels 0, is only a pause.
  - pause: bit 7 clear = n × 10 ms (0..1.27 s); bit 7 set = (n & 7F) × 250 ms (up to 31.75 s).
- **Running:** the flashes run in order, then start again; the pause after the last one is the pause between repeats.
  The tag sleeps between flashes. A new command replaces the pattern at once.
- **Not during work:** no flashes while the tag receives data or refreshes its display. A tag with a low battery refuses
  or stops a pattern.
- **State:** CHECKIN TLV 0A, when it changed ([5](05-checkin.md)). The pattern is kept in RAM only: after a reboot the
  LED is off (and no TLV 0A is sent for that); the coordinator may send the pattern again while it should still run.

## Storage mode

For tags put away without a battery: the screen is left blank so nothing burns in, and the tag no longer belongs to
the network. On STORAGE the tag:

1. **Confirms first.** It checks in again at once with `ackSeq` = this command, and waits for the answer: a REPLY or
   the authenticated ACK both mean the AP has the check-in. Without an answer it checks in again after 1 s, at most 3
   check-ins in all (each with its usual frame retries). (Once its key is gone it can no longer send an authenticated
   check-in.) It does the rest also when no answer came: it was told to. While it does this it carries out no other
   command.
2. **Forgets its pairing:** key, pairing code, its name (feature NAME), message counters (the epoch store may stay)
   and the stored image: its
   records go, so it is never drawn again (the pixel data itself may stay in flash). After the next power-on it is an
   unpaired tag that shows a pairing code.
3. **Blanks the screen** with two full refreshes to white (paper colour on every plane), each with the tag's longest,
   clearing refresh (the full-refresh mode with the most time, [9](09-refresh-modes.md); a tag without refresh modes
   uses its normal full refresh).
4. **Sleeps until the power is removed:** radio off, no timer wake, no button or RF wake. Nothing on the screen
   (no "sleeping" text, no icons). A tag that cannot sleep without a wake source sleeps as long as it can and goes
   back to sleep without using the radio.

The coordinator forgets the tag (its record, and its key at every AP) when the acknowledgement arrives. A tag without
the feature does not get the command.

## Diagnostics screen

A tag with feature DIAG has a diagnostics screen: what is on it is the tag's choice (for example its MAC, firmware,
battery, signal both ways, AP and channel, last reset reason). It shows it:

- on command DIAG (15), `[seconds(2)]`: for that many seconds, about a minute when 0 or absent;
- on tags that wake on NFC: when a phone touches the tag **three times within a minute**.

Then the tag draws its picture again (or its status screen when it has none). A new image ends the diagnostics screen
too. The command is acknowledged like any other; the screen is drawn after the check-in.

## The tag's name

A tag with feature NAME keeps a name of its own: printable ASCII characters (0x20 to 0x7E), at most `max` of them, where
`max` is 16 to 20 as the tag reports it (a tag with little room for settings keeps fewer), stored with its settings,
not with the factory data. It shows it on its status screens (at least "AP found" and diagnostics, where there is
room), so a tag can be told apart without a coordinator. It reports `max` and its name in identify TLV 16.

- **NAME** (18) `name(n)`, n 0 to `max`: the new name; n = 0 clears it. A tag ignores the command when n > `max` or a
  byte is outside 0x20 to 0x7E. A tag showing a status screen draws it again with the new name.
- **Never in the clear:** the name travels only in the command and in identify, both encrypted with the tag's key
  ([2](02-security.md)). It is not in the JOIN_REQ, not on the pairing screen, and not in setup mode.
- **Kept:** across UNPAIR and pairing with another coordinator. **Cleared:** by STORAGE (storage mode), and where a
  tag has a factory reset, by that.

What a coordinator does with it (recommended): a rename it makes is sent to the tag (as NAME, the first `max`
characters, other characters as `?`); a tag it pairs that has a name while the coordinator has none for it gives it that name; when
the two differ after pairing, the coordinator's name wins and is sent.

## Battery type

A tag that runs on cells of more than one kind says which it knows in identify TLV 19 ([7](07-identify.md)), each with
its own thresholds, and which one it uses now. The kinds:

| type | | |
|---|---|---|
| 0 | PRIMARY | cells that are not recharged: alkaline, lithium, coin cells. The default |
| 1 | NIMH | NiMH cells (rechargeable AA/AAA, 1.2 V each) |

Two NiMH cells give about 2.4 V for most of their charge, where two alkaline cells are nearly empty: with the
thresholds for type 0 such a tag would show its low-battery icon for most of the charge.

- **BATTERY** (20) `type`: use the thresholds of this type from now on: stored with the tag's settings, in use at
  once (the next battery check, the icon). A tag ignores a type it doesn't list in TLV 19. Its next identify shows
  the new type; a coordinator that wants to see it at once sends IDENTIFY after the ack.
- **Kept:** across UNPAIR and pairing with another coordinator: the tag announces it in identify, and a coordinator
  takes the tag's type as the setting. **Cleared** (back to type 0): by STORAGE, and where a tag has a factory reset,
  by that.
- A tag only changes its thresholds: how it measures stays the same. Which thresholds it has per type is the tag's
  own business (they depend on its display and flash chip), TLV 19 only reports them.

## Bootloader update

Some tags keep a bootloader from their first firmware (for example a Solum M3 migrated from OEPL1). A firmware that
carries a newer bootloader advertises feature BOOT_UPDATE and reports in identify TLV 13 (`state version(2)
[lastResult]`) whether an update is possible. The tag never replaces its bootloader by itself: only BOOT_UPDATE does,
sent when a user asked for it after a warning. A power cut while the first flash page is rewritten leaves a tag that
only a programmer can recover.

On BOOT_UPDATE the tag acknowledges the command first (as for STORAGE), checks its battery (as for a firmware update),
and writes the new bootloader: first a stub in the first page that starts the firmware directly (so a reset during the
next steps still boots), then the other pages, then the first page last; every page is verified. It reports the result
in TLV 13 of a new identify packet (lastResult: 0 done, 1 not needed, 2 battery too low, 3 flash protected, 4 verify
failed, 5 refused: a bootloader the firmware doesn't know, state 2). A tag without the feature does not get the
command; the coordinator offers it in state 1, and in state 3.

**A power loss during the update.** While the stub is in the first page (between the first and the last step), the tag
starts its firmware directly, and reports state 3, "update unfinished". It has no bootloader then, so it can't
install a firmware update: it refuses one (the coordinator sends none), and another BOOT_UPDATE finishes the job,
writing only the pages that still differ. Only a power loss while the first page itself is erased or written (twice
at most, about 85 ms each) leaves a tag that needs a programmer. The firmware must not take its interrupts from the
first page (on the nRF52811: it sets its own vector table at start), since what's there changes during the update.

`testHalt` (optional, test firmware only: nRF52811 builds with BOOT_TEST): stop the update and wait for the power to be
cut, at 1 after the stub, 2 after the second page, 3 with the first page erased. Other firmware ignores it.

## RF wake

A tag with RF wake on can be woken from its sleep by an unmodulated 2.4 GHz carrier from a few centimetres away (for
example an nRF24L01 constant carrier, 20 × 10 ms), not by ordinary 802.15.4 traffic. It is meant for a dedicated
remote; the APs don't send it. It costs about 1 µA of sleep current on the ZBS243. The tag checks in 5 s after the wake,
with wake reason 1.
