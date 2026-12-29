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

## Delivery

`cmdSeq` identifies a command.
- **Acknowledgement:** CHECKIN TLV 14 (`ackSeq`) is the last command the tag carried out. The AP and the coordinator
  drop a command once it is acknowledged, so a REPLY that got lost on air costs nothing: the next check-in gets the
  command again.
- **Once only:** a tag MUST NOT carry out the same `cmdSeq` twice (except IMAGE, which is idempotent: an image already
  on screen is just acknowledged).
- **REBOOT, UNPAIR and SET_MAC** can't be acknowledged across the tag's reset, so the AP drops them once sent.
- **IMAGE** stays until the tag reports the new image id (TLV 06 or 12), or for firmware until it acknowledges or
  reports the new version.
- **One at a time:** the coordinator keeps a queue per tag and gives the APs only its head.

## RF wake

A tag with RF wake on can be woken from its sleep by an unmodulated 2.4 GHz carrier from a few centimetres away (for
example an nRF24L01 constant carrier, 20 × 10 ms), not by ordinary 802.15.4 traffic. It is meant for a dedicated
remote; the APs don't send it. It costs about 1 µA of sleep current on the ZBS243. The tag checks in 5 s after the wake,
with wake reason 1.
