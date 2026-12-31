# 3. Radio and messages

## Radio

- **IEEE 802.15.4** (2.4 GHz, O-QPSK), **channels 15, 20, 25 and 26**, PAN id `0x4F32`.
- Data frames with PAN ID compression and 64-bit source addresses:
  - broadcast: `41 C8 seq 32 4F FF FF src[8]`;
  - unicast: `41 CC seq 32 4F dst[8] src[8]`, or `61 CC ...` with the ACK request bit.
- **Every AP has its own channel**, assigned by the coordinator when the AP is added: 20 first, then the free channel
  farthest from the used ones. With more than four APs the least used channel is shared.
- **Tags check the channel before sending** (CCA, at most about 5 ms of backoff).
- **ACKs follow 802.15.4 timing:** an ACK starts 192 µs (12 symbols) after the frame it answers. An AP may need up to
  100 µs to listen again after sending, so an ACK that starts earlier is lost (the EFR32 needed 182 µs until AP 030F,
  and missed most 88MZ100 ACKs). A tag doesn't depend on ACKs for image parts: it asks for a missing part again.
- **The payload** starts with the message type (byte 0). Types below 0x40 are plain; 0x40 and up are sealed
  ([2. Security](02-security.md)): `type | ctr(4) | AES-CCM ciphertext | MIC(8)`.

## Tag <-> AP messages

| type | name | direction, protection | body |
|------|------|-----|------|
| 01 | JOIN_REQ | tag -> broadcast, plain | `proto(=2) hwType fwVer(2) width(2) height(2) colors flags rejects`; flags bit 1 SETUP: the tag is in setup mode and expects a JOIN_ACCEPT under key id 3; bit 2 MODEL: the 10-byte model code of its label follows ([14](14-setup.md)) |
| 02 | JOIN_WAIT | AP -> tag, plain | `channel poll_s` |
| 41 | JOIN_ACCEPT | AP -> tag, Kp (key id 1), sealed by the coordinator | `Kt(16) netId(8) channel interval(2) rsv` |
| 03 | DISCOVER | tag -> broadcast, plain | `ctr(4) flags` |
| 42 | AP_HERE | AP -> tag, Ka | `echoCtr(4) channel apRssi apLqi nTags` |
| 57 | CHECKIN | tag -> AP, Ka | `flags [TLVs]`, see [5. CHECKIN](05-checkin.md) |
| 52 | REPLY | AP -> tag, Ka | `echoCtr(4) interval(2) cmdSeq(2) apRssi apLqi cmd args...`, see [6. Commands](06-commands.md) |
| 06 | ACK | AP -> tag, plain | `token(8) apRssi`: authenticated "nothing new" |
| 55 | ASSOC | tag -> AP, Ka | `idx total data`: one part of the identify packet, see [7. Identify](07-identify.md) |
| 56 | ASSOC_ACK | AP -> tag, Ka | `echoCtr(4) mask apRssi apLqi` |
| 53 | BLOCK_REQ | tag -> AP, Ka | `imageId(4) block(2) blockShift partSize burst gapQ flags mask(8)`, see [8. Images](08-images.md) |
| 54 | PART | AP -> tag, Ka | `echoCtr(4) block(2) part data` (encrypted image data) |
| 05 | PART_AUTH | AP -> tag, plain | `imageId(4) block(2) part blockMac(8) data` (authenticated image data) |
| 07 | BLOCK_WAIT | AP -> tag, plain | `imageId(4) block(2) waitMs(2)`: the AP is fetching this block; the burst follows |

Retired: `51`, the first CHECKIN with a fixed 16-byte part. APs from firmware 0309 don't answer it.

## Signal strength both ways

- In AP_HERE, REPLY and ASSOC_ACK the AP reports how it heard the tag's frame (`apRssi`, `apLqi`).
- The tag measures the other direction itself and reports it in CHECKIN TLV 11 when it moved by 3 dB or more.
- The coordinator therefore sees both directions, and a tag chooses its AP by the weaker of the two
  ([4. Tag behaviour](04-tag-behaviour.md)).

## Timing

- **A tag listens 40 ms** after its last frame for the answer (REPLY or ACK after a CHECKIN, ASSOC_ACK after the last
  identify part). The AP answers within a few ms.
- **A tag polls every 3 s** while it waits to be paired, on the channel of the AP that answered.
- **Scanning** listens 60 ms per channel for AP_HERE.
- **APs pace image bursts** themselves; see [8. Images](08-images.md).

## Size limits

- An 802.15.4 frame is at most 127 bytes. With the 21-byte header, type, counter (5), MIC (8) and FCS (2), a sealed
  body can be 91 bytes.
- A CHECKIN body is at most 64 bytes, because the AP forwards at most 64 to the coordinator.
- Command bytes in a REPLY (cmd and args) are at most 24 bytes (the AP's MAX_CMD).
