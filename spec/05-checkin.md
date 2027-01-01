# 5. CHECKIN

A check-in (type 57, sealed under Ka) is the tag's regular "I'm here". Its body is `flags`, then **only the TLVs the
AP has not had yet**. A field counts as delivered when the check-in carrying it got an answer (ACK or REPLY); until
then the next check-in carries it again. A check-in with nothing new is just the flags byte.

## Flags (in every check-in)

| bit | meaning |
|---|---|
| `01` | boot: the first check-in after a reset |
| `02` | paired |
| `04` | the last transfer failed |
| `08` | battery low (set while it is low) |
| `10` | firmware accepted and being applied |
| `20` | firmware refused |
| `40` | the last display session failed (details in TLV 01) |
| `80` | the display was given up (after repeated failures; a new image gives it one more try) |

## TLVs

`type len value`; receivers skip types they don't know.

| type | len | content | sent |
|---|---|---|---|
| 01 | 1 | display faults of the last failed session: `01` no answer to reset, `02` power-on did not complete, `04` refresh did not start, `08` refresh did not finish, `80` unknown | while the fault stands |
| 02 | 2 | the interval the tag runs with (s) | after boot, and when it changed. The AP remembers it for its ACK decision |
| 03 | any | battery probe data | test builds only |
| 04 | 1 | capabilities: `01` battery voltage from a gauge, `02` battery low/OK only, `04` RF wake supported, `08` RF wake on, `10` NFC chip found, `20` sends TLV 06 | after boot, and after an RF_WAKE command |
| 05 | 2-3 | `wake reset [button]`. **wake:** 0 timer, 1 RF, 2 GPIO (a button or another pin), 3 NFC field, FF unknown (after boot). **reset** (with flag `01`): 0 power-on (also a brown-out), 1 watchdog or software reboot, 2 software reboot, 3 the low-battery guard held the tag back. **button** (optional, with wake 2): which button, 1..10 as OEPL1's WAKEUP_REASON_BUTTON1..10 (1 and 2 the tag's own, 3..10 added by users); 0 or absent = unknown | after boot, and after a wake that is not the timer |
| 06 | 4 | image id now on screen | once, right after a refresh |
| 07 | 3 | NFC write result: `status bytes(2)`; status 0 written and verified, 1 no chip, 2 chip did not answer, 3 read-back differs, 4 larger than the NDEF area, 5 transfer failed | once, after the write |
| 08 | 3 | `loadedMv(2) state`: the supply with the radio on, and what the tag makes of it. **state:** 0 normal; 1 too low for firmware updates (the tag refuses them with flag `20`; the coordinator refuses to queue them); 2 empty: this is the last check-in, the tag stops using radio, display and flash and only measures again, rarely | with TLV 10, by tags with feature MEASURE and by tags with the low-battery guard ([4](04-tag-behaviour.md#6-battery)) |
| 09 | 4 | `mode time(2, 0.1 s) sinceClear`: the refresh that really ran ([9. Refresh modes](09-refresh-modes.md)); for a sequence its last mode and the total time | with TLV 06, after a REDRAW, and with the next check-in after a refresh of the tag's own |
| 0A | 1 | LED state: 0 off (time is up, or switched off), 1 running, 2 ended by a button or a phone, 3 off because of a low battery or no network | when it changed, by tags with identify TLV 11; not after a boot (a boot means off) |
| 10 | 3 | `mv(2) temp(int8, °C)` | after each measurement |
| 11 | 2 | `rssi(int8) lqi`: how the tag hears the AP | after boot, and when it moved by 3 dB or more |
| 12 | 4 | image id stored | after boot and whenever it changes |
| 13 | 2 | firmware version | after boot |
| 14 | 2 | `ackSeq`: the last command carried out | when it changed; the AP then clears that command |

**New TLVs** (free: 0B..0F, 15 and up) need no protocol change: the AP and the coordinator skip types they don't
know. Send them only when they changed, like the others. Register the number in
[../definitions/oepl2.yaml](../definitions/oepl2.yaml) first.

This frequent, small status belongs in CHECKIN; the rare, larger self-description goes in the identify packet
([7](07-identify.md)). The coordinator fills in what a check-in did not carry from what it knows about the tag.

## ACK or REPLY

The AP answers every check-in it can verify:
- **REPLY** (sealed) when it has a command for the tag, or when the tag's TLV 02 interval differs from the one the
  coordinator wants. It carries the interval, the command and the AP's reading of the check-in.
- **ACK** (plain, 8-byte token) when there is nothing new: no command pending, and the tag's interval is right. The
  token is bound to the check-in ([2. Security](02-security.md)); the tag compares 8 bytes and sleeps.

## Size: one frame, always

A check-in is a single 802.15.4 frame, and so is the answer.
- **On air:** header 21 + type and counter 5 + body + MIC 8 + FCS 2. With nothing new the body is 1 byte: 37 bytes.
  Right after boot about 30 bytes of body; at most about 54 with every TLV at once.
- **Room:** the frame allows a body of 91 bytes, but the AP forwards at most 64 body bytes to the coordinator. A body
  must stay within 64 until the APs forward more.
- **Cost:** about 32 µs of transmitting per byte, roughly 0.2 % of a check-in's charge.
