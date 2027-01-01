# 8. Images and transfers

Images, firmware and NFC content all travel the same way: an IMAGE command announces `id(4) size(4) type flags`,
and the tag fetches the data block by block at its own pace.

## IMAGE flags

| bit | meaning |
|---|---|
| `01` | authenticated only: parts come as PART_AUTH with block MACs, not encrypted (always set for firmware and NFC) |
| `02` | store it, don't draw it |
| `04` | force (firmware): accept another build, and where the tag supports it the same version |

## BLOCK_REQ: the tag states its own pace

`imageId(4) block(2) blockShift partSize burst gapQ flags mask(8)`

| field | meaning |
|-------|---------|
| `blockShift` | block size `1 << blockShift`: 10 (1 KB) up to 12 (4 KB) |
| `partSize` | data bytes per part: at most 88 for PART_AUTH, 84 for PART |
| `burst` | most parts per request: what the tag can buffer |
| `gapQ` | minimum gap from the end of one part frame to the start of the next, in 0.25 ms |
| `flags` bit0 | send parts with the ACK request bit; the AP retries up to 3 times itself |
| `mask` | bit i = send part i (lets a tag ask for only the parts it missed) |

The identify packet's TLV 07 says what a tag can do at most; BLOCK_REQ says what it asks for now. For example the
ZBS243 asks for 1 KB blocks, 80-byte parts, bursts of 13 and gap 0, with ACKs.

**Pacing:** the AP paces bursts with its own timer, so link jitter doesn't matter. After an ACKed frame the AP waits
0.8 ms before the next one (otherwise the next CCA sees the tag's ACK tail as a busy channel). CCA or no-ACK failures
are retried up to 3 times with 0.3–0.7 ms of backoff.

## Parts

- **PART** (sealed, Ka): `echoCtr(4) block(2) part data`. Encrypted, and bound to the request by the echoed counter.
- **PART_AUTH** (plain): `imageId(4) block(2) part blockMac(8) data`. Every part of a block carries the block's MAC.
- **Block MAC:** 8-byte CBC-MAC under Kmac over `B0 = imageId(4) block(2) len(2) "OP2BLKMC"`, then the block data,
  zero-padded. A mismatch means the tag fetches the whole block again.

## BLOCK_WAIT

An AP keeps image data in a chunk cache that the coordinator fills ([12](12-ap-link.md#images-at-the-ap)). When a
block isn't there yet, the AP answers BLOCK_WAIT (`imageId(4) block(2) waitMs(2)`), asks the coordinator for it, and
sends the burst as soon as it arrives. The tag keeps listening for the announced time (up to 8 waits per attempt)
instead of asking again at once.

## After the transfer

- **An image:** the tag draws it (unless flag `02`), then checks in at once with TLV 06 (on screen) and 12 (stored).
- **Firmware:** see [10](10-firmware-update.md). **NFC content:** see [11](11-nfc.md).
- **A failed transfer** sets flag `04` in the next check-in; the coordinator offers it again.

## Data types

| type | content |
|---|---|
| 20 | raw 1bpp: the first (black) plane only, in the buffer layout below; for a tag that reports format bit 0 (identify TLV 06). The coordinator may send 21 instead |
| 21 | raw 2bpp: the first (black) plane, then the second (accent) plane, each in the buffer layout below |
| 30 | zlib: `rawLen(4)`, then an RFC 1950 stream that inflates to exactly the type-21 buffer, made with a window no larger than the tag reported (identify TLV 06) |
| 31 | G5: a 6-byte OEPL header (`6 width(2) height(2) 2`, see below), then both planes as one `w × 2h` CCITT G4-style image |
| E1 | NFC content ([11](11-nfc.md)) |
| F1 | tag firmware ([10](10-firmware-update.md)) |

The coordinator sends the smallest of the formats the tag supports. A palette index sets bit 0 in the first plane and
bit 1 in the second; so on a black/white/red panel index 1 is black, 2 is red, and a 4-colour panel's index 3 sets both.

## Buffer layout

Identify TLV 03 gives the picture as the user sees it (w × h); TLV 04 gives the quarter turns into the buffer:

| rotation | buffer (x, y) shows picture pixel | buffer width × height |
|---|---|---|
| 0 | (x, y) | w × h |
| 1 | (w-1-y, x) | h × w |
| 2 | (w-1-x, h-1-y) | w × h |
| 3 | (y, h-1-x) | h × w |

Each buffer line is `ceil(width / 8)` bytes, MSB first unless TLV 04 says otherwise. For odd rotations the G5 header
gives the height first: `6 height(2) width(2) 2`, where height and width are those of one plane in the buffer.
