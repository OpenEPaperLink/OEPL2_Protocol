# 12. Coordinator <-> AP link

## Transport

A byte stream: the AP's USB serial port, a hardware UART, or TCP through a TCP-to-UART bridge. The stream is
authenticated end to end, so a bridge can carry it unchanged. Frames are SLIP (C0/DB), each
`cmd(1) | payload | crc16-CCITT(2, LE)`.

## Plain frames

| cmd | dir | payload |
|-----|-----|---------|
| 01 HELLO | c->a | `ver(=2) Nc(16)` |
| 81 HELLO_AP | a->c | `ver mac(8) Ns(16) fwVer(2)` |
| 02 CONFIG_SET | c->a, **USB only** | TLVs: `03 psk(16)`, `04 name` |
| 82 CONFIG_OK | a->c | `mac(8) status` |
| 03 CONFIG_GET | c->a, any link | |
| 83 CONFIG_INFO | a->c | `mac(8) hasPsk claimable 0(4) fwVer(2) chip` (chip 6 = ESP32-C6, 2 = ESP32-H2, 21 = EFR32MG21, 24 = EFR32MG24); claimable 1 = no PSK and in the claim window (below) |
| 04 CLAIM | c->a, any link | `coordPub(32)`, then TLVs: `04 name` |
| 84 CLAIM_OK | a->c | `mac(8) status apPub(32)`; status 0 = a pending PSK is derived, 1 = the AP has a PSK, 2 = the claim window is over, 3 = failed (apPub then absent) |
| 8F ERROR | a->c | |
| 10 SEALED | both | `ctr(4) ciphertext MIC(8)` |

## Provisioning

An AP needs a link PSK before it can open a session.

- **Over USB:** CONFIG_SET sets the PSK directly. It is accepted on USB only, the one link where the person setting up
  the AP is physically there.
- **Over any link: claiming.** For an AP without a USB link (for example an EFR32 behind a TCP-to-UART bridge), or
  set up from a distance. It is accepted only while the AP has no PSK, and only in the **claim window**: the first
  10 minutes after power-on.
  1. The coordinator makes a fresh X25519 key pair and sends CLAIM with its public key.
  2. The AP makes a fresh key pair of its own, computes the shared secret, and answers CLAIM_OK with its public key.
     An all-zero shared secret is refused (status 3).
  3. Both derive `PSK = SHA-256("OEPL2-CLAIM" | shared(32) | apMac(8) | coordPub(32) | apPub(32))[0..15]`.
  4. The AP keeps the PSK **pending** in RAM. It stores it only when a session opened with it succeeds (HELLO, then a
     SESSION whose MIC verifies under the pending PSK). A lost CLAIM_OK therefore leaves the AP unclaimed. A new CLAIM
     replaces a pending PSK, and a power cycle forgets it.
  5. Then the AP has a PSK like any other: further CLAIMs get status 1. Only a reflash that erases the key, a
     CONFIG_SET over USB, or a release by its coordinator (below) makes way for a new one.
- **What it protects against:** a passive listener on the network learns nothing about the PSK. Someone who can
  intercept and change traffic during the claim (a man in the middle), or who claims the AP first, can take it over.
  That is why the window is short, why the coordinator warns before claiming, and why USB is the safer way where there
  is one. The coordinator shows the AP's MAC (from CONFIG_INFO) so it can be checked against the AP's label.

### Release

An AP stays with the coordinator that holds its PSK: it takes a new one only over USB or by a claim, and a claim only
while it has none. To move an AP to another coordinator without a USB link or a reflash, its coordinator releases it:

1. The coordinator sends RELEASE in its session (so only the holder of the PSK can). The payload is fixed, against a
   stray record.
2. The AP erases the PSK and its name, reads them back, and answers EV_RELEASED: status 0 when they are gone, else 2,
   and then it keeps its PSK. Status 0: the AP restarts, which also drops every tag key it held and opens the claim
   window of a fresh start.
3. The new coordinator claims it within that window, as a new AP. The old one forgets the AP once it saw status 0.

An AP that is released and not claimed in time has no PSK: it can be claimed after its next power-on, or provisioned
over USB.

## Secure channel

- **Keys:** `K_c2a = CBC-MAC(PSK, "OEPL2-LINK-C2A" 00 00 | Nc | Ns)`, and `K_a2c` the same with `"OEPL2-LINK-A2C"`.
  Both are the 48-byte, fixed-length CBC-MAC.
- **Records:** AES-CCM (M = 8), nonce `dir(1: 1 = c2a, 2 = a2c) | ctr(4) | 00 × 8`, AAD = `10 | ctr`. ctr starts at
  0 and strictly increases per direction.
- **Opening a session:** the coordinator's first record must be SESSION; the AP answers AP_READY. A wrong PSK fails the
  first MIC, and the connection is dropped.

## Messages inside SEALED

Byte 0 is the type.

| type | dir | payload |
|------|-----|---------|
| 20 SESSION | c->a | `session(2) netId(8) channel pan(2) txPower` |
| A0 AP_READY | a->c | `mac(8) fwVer(2) nTags nImages chip channel trial`, then `maxTags(2) chunks(2) freeHeap(4) nTags(2) marker`; trial 1 = new firmware not yet confirmed; marker = `OEPL2-AP/<chip>/<link>/<version>` |
| 21 TAG_SET | c->a | `tag(8) Ka(16) lastCtr(4)` |
| 22 TAG_DEL | c->a | `tag(8)` |
| 23 CMD_SET | c->a | `tag(8) cmdSeq(2) interval(2) flags len cmd...` (flags bit0: once only, dropped once delivered) |
| 24 IMG_PUT | c->a | `imageId(4) total(4) type flags offset(4) data` (a chunk, up to 1 KB) |
| 25 IMG_DEL | c->a | `imageId(4)` |
| 26 JOIN_SET | c->a | `tag(8) mode frame...`; mode 0 wait, 1 accept (frame = the complete JOIN_ACCEPT MAC frame for this AP), 2 ignore |
| 27 PING | c->a | `t(4)`, answered by A7 PONG `t(4)` |
| 28 | | retired (Wi-Fi coexistence) |
| 29 PACE | c->a | `gapQ ack` (FF = the tag's own): an override for benchmarks |
| 2A RF_ENABLE | c->a | `on`: 0 = no transmissions at all, received frames dropped; 1 = resume. Sent after every session start |
| 2B JOIN_OPEN | c->a | `open`: the pairing window. 0 = JOIN_REQs from tags without a JOIN_SET entry get no answer and are not forwarded |
| 2C IMG_INFO | c->a | `imageId(4) total(4) type flags`: an image exists; its chunks come with IMG_PUT |
| 2D OTA_BEGIN | c->a | `size(4)`: AP firmware update, below |
| 2E OTA_DATA | c->a | `offset(4) data` (up to 1 KB) |
| 2F OTA_END | c->a | `reboot` |
| 30 STATS | c->a | answered by B0 EV_STATS |
| 31 OEPL1_CFG | c->a | `mode nextCheckIn(2)`: [13. OEPL1 bridge](13-oepl1-bridge.md) |
| 32 OEPL1_OFFER | c->a | `tag(8) imageId(4) size(4) dataVer(8)` (size 0 = withdraw) |
| 33 OEPL1_DATA | c->a | `imageId(4) block offset(2) data(<= 1 KB)` |
| 34 TX_POWER | c->a | `dBm` (int8): the radio clamps it to what it supports and answers B3 |
| 35 SCAN | c->a | `mask(4) perChannel(2) slice gap(2)`: measure channels, see "Channel measurement" below. mask 0 stops a running scan |
| 36 RELEASE | c->a | `"OEPL2-RELEASE"` (13 bytes ASCII): erase the link PSK and restart claimable, see "Release" above (AP fw 0312) |
| A1 EV_JOIN | a->c | `tag(8) rssi lqi joinReq...` |
| A2 EV_CHECKIN | a->c | `tag(8) ctr(4) rssi lqi cmdSeqSent(2) body` (the CHECKIN body as received, up to 64 bytes) |
| A3 EV_BLOCK | a->c | `tag(8) imageId(4) block(2) sent retries noAck` |
| A4 EV_HEARD | a->c | `tag(8) rssi lqi type dst(8)`: frames for other APs, for roaming |
| A5 EV_IMG_MISSING | a->c | `tag(8) imageId(4)` |
| A6 EV_NEED_SESSION | a->c | |
| A8 EV_LOG | a->c | text |
| A9 EV_AUTHFAIL | a->c | `tag(8) type ctr(4) reason`: 1 no key, 2 replayed counter, 3 MIC |
| AA EV_DISCOVER | a->c | `tag(8) rssi lqi answered` |
| AB EV_ASSOC | a->c | `tag(8) len(2) TLVs` (the complete identify packet) |
| AC EV_OEPL1 | a->c | `tag(8) type rssi lqi channel payload(<= 24)` |
| AD EV_OTA | a->c | `status offset(4) text`: 0 acknowledged up to offset, 1 done, 2 refused, 3 wrong image, 4 link type differs |
| AE EV_BLOCK_NEED | a->c | `imageId(4) chunk(2) count`: send these 1 KB chunks |
| AF EV_TAG_EVICTED | a->c | `tag(8)`: the tag table was full; this least recently active tag was dropped |
| B0 EV_STATS | a->c | 10 counters (u32) since the last STATS: block requests, served, deferred, waits, deferred served, chunk requests, chunks in, chunks evicted, tags evicted, key requests; then `tags(2) maxTags(2) chunksUsed(2) freeHeap(4)`, then `linkBad(4)`: link frames the AP had to drop |
| B1 EV_OEPL1_NEED | a->c | `tag(8) imageId(4) block` |
| B2 EV_OEPL1_XFER | a->c | `tag(8) kind block parts frames lateMs(2)`: kind 0 block sent, 1 complete, 2 refused |
| B3 EV_TXPOWER | a->c | `dBm` (int8): what the radio applied |
| B4 EV_SCAN | a->c | 40 bytes per measured channel, see "Channel measurement" below |
| B5 EV_RELEASED | a->c | `status`: 0 the PSK is erased and the AP restarts now; 1 refused (the payload isn't the one above), 2 not stored (the AP keeps its PSK) |

## AP behaviour

### Without a coordinator

- **Rule:** an AP serves tags (JOIN, DISCOVER, CHECKIN, BLOCK_REQ, OEPL1 frames) only while it has a coordinator
  session and an authenticated record from the coordinator in the last 30 s. The coordinator pings every 5 s.
- **Effect:** an AP whose coordinator went down, or that was powered up on its own, stays silent. Its tags miss their
  check-ins and scan for an AP that is managed.
- **Recovery:** when the coordinator comes back, the AP gets every tag's key, command and image again, and a new
  counter session.

### Pairing window

With a live coordinator and pairing closed (JOIN_OPEN 0), a JOIN_REQ from a tag the AP has no entry for gets no answer
and is not forwarded. Tags the coordinator announced (JOIN_SET) or holds a key for are answered.

### Images at the AP

An AP keeps image descriptors and a **chunk cache** of 1 KB chunks (least recently used out, sized from its memory),
not whole images.
1. When a tag's image becomes active, the coordinator sends IMG_INFO and the first chunks to the tag's AP.
2. A BLOCK_REQ whose chunks are all cached is served at once; then the AP asks for the next block's chunks
   (EV_BLOCK_NEED, read-ahead), so the tag's next request finds them waiting.
3. A BLOCK_REQ for a block that isn't cached is deferred: the AP asks for the missing chunks, answers BLOCK_WAIT, and
   sends the burst as soon as they arrive (within 1.5 s). A chunk asked for but not received is asked for again after
   100 ms.
4. An unknown image id: EV_IMG_MISSING; the coordinator answers with IMG_INFO and the first chunks.

Identical firmware for several tags gets one image id, so an AP caches its chunks once. The coordinator deletes an image
at the APs (IMG_DEL) only when no tag has it queued any more.

### Tag table and keys on demand

- The AP's tag table is sized from its memory. When it is full, the tag quiet longest is dropped (preferring tags with
  nothing pending), and the AP reports it (EV_TAG_EVICTED).
- **A tag the AP has no key for** isn't answered; the AP asks the coordinator for the key (EV_AUTHFAIL "no key", at most
  once per second per tag), and the tag's next attempt goes through.
- **At connect** the coordinator gives an AP keys up to 3/4 of its table: its own tags first, then tags it has heard,
  then the most recently seen. Everything else comes on demand; tags with something queued always get their key.

### AP firmware update over the link

- **Flow:** OTA_BEGIN(size), then OTA_DATA one chunk at a time; each is acknowledged with EV_OTA(0, next offset), or
  answered with where the AP stands, so a lost record is resent. Then OTA_END(reboot).
- **Checks, in order:** the chip id in the image header; the `OEPL2-AP/...` marker; over a UART session the link type
  must equal the running one (an AP behind a bridge that boots firmware without that UART would be lost); then the
  platform's own image verification.
- **Trial and rollback:** the new image boots on trial and confirms itself when a coordinator session comes up. Without
  one within 120 s it restarts, and the previous image comes back.

## Channel measurement

The coordinator can ask an AP how busy channels are, to pick a quiet one for it: when the AP is added (before it has
tags) and on request. AP firmware 030D and later; an older AP ignores SCAN.

**SCAN** (35): `mask(4) perChannel(2) slice gap(2)`, little endian.
- `mask`: bit n = channel n (11..26). Every channel can be measured; only 15, 20, 25 and 26 can be chosen.
- `perChannel`: the total time to measure each channel, in ms.
- `slice`: ms per visit to a channel; `gap`: ms back on the AP's own channel between visits.
- **With tags, the AP keeps them served:** at most 20 ms per visit (a tag's check-in, with its retries, takes about as
  long), at least 1000 ms between visits, and no visit while a transfer or a pairing exchange is going on, nor within
  about 200 ms of a frame from one of its tags. A measurement costs a tag at most one missed check-in.
- `mask` 0 stops a running scan.

**EV_SCAN** (B4), one per channel once that channel is done, 40 bytes:

| bytes | field | |
|---|---|---|
| 0 | channel | |
| 1 | flags | bit0 = the AP's own channel, bit1 = the last one of this scan, bit2 = stopped early |
| 2-3 | listenMs | time spent listening for frames |
| 4-5 | samples | energy samples taken |
| 6-7 | busy | samples at or above -75 dBm |
| 8, 9 | avg, max | dBm (int8) over the energy samples |
| 10-17 | hist | the share of samples per level (255 = all): below -95, -95, -85, -75, -65, -55, -45, -35 dBm and up |
| 18-24 | Zigbee-like | `frames(2) airtime(4, µs) max(int8 dBm, -128 = none)`: 802.15.4 frames without MAC security, and ACKs |
| 25-31 | Thread-like | the same, for frames with MAC security or a newer frame version |
| 32-38 | other OEPL2 | the same, for PAN 0x4F32 frames from tags that are not in this AP's table, and from other APs |
| 39 | reserved | |

- The kinds of traffic are a guess from the frame header.
- The AP's own tags and frames are not counted in the groups, but show in the energy on its own channel.
- **Something else** (Wi-Fi, Bluetooth, a microwave oven) is the busy share minus the airtime share of the three
  groups (airtime / listenMs), never below 0: an estimate, as frames and energy are measured in turns.

**Choosing** (coordinator):
- **From the last day, not one snapshot:** traffic comes and goes over minutes, so the coordinator keeps each AP's
  results per channel for 24 hours and ranks by a high value (the 90th percentile), not by the last measurement.
- **Not usable:** a channel busy nearly all the time without 802.15.4 frames (a constant signal: an interferer, or a
  harmonic of a nearby clock) is never recommended.
- **The order:** among 15, 20, 25 and 26, leaving out other APs' channels (with more than four APs, the least used
  one): the lowest busy share, then the fewest foreign frames per second. When channels are about as quiet (within 3
  points), the AP's current channel wins, since a move costs its tags a search; otherwise the one farthest from the
  other APs.
- **A new AP** measures all channels at its first connection, then the four usable ones three more times a minute
  apart, and moves only then (it has no tags yet). A channel set by hand stays; automatic moves of an AP with tags are
  off by default.
