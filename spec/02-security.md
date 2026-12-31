# 2. Security

## Keys

| key | who has it | use |
|-----|------------|-----|
| `Kp` = KDF(code, tagMac) | tag, coordinator (briefly) | JOIN_ACCEPT only (key id 1) |
| `Kt`, random per tag | tag, coordinator | never used on air; only to derive Ka |
| `Ka` = AES(Kt, `"OEPL2AP" 00` &#124; apMac(8)) | tag, coordinator, that one AP | all tag <-> AP traffic (key id 2) |
| `Kmac` = AES(Ka, `"OEPL2-BLOCK-MAC" 00`) | as Ka | block MACs of authenticated-only image parts |
| link PSK (16 bytes, per AP) | AP, coordinator | the coordinator <-> AP channel ([12](12-ap-link.md)) |

Consequences:
- **An AP never sees Kt**, so one compromised AP cannot speak for the others.
- **A frame sealed for AP 1 does not verify at AP 2**, so frames can't be replayed from one AP to another.
- **The tag derives Ka for any AP it meets.** An AP it has never been introduced to can't answer it, because it lacks Ka.
- **A compromised tag is one compromised tag:** its Kt is its own, random, and says nothing about other tags.

## Pairing code and KDF

- **The code:** 15 random letters from the alphabet `abcdefghijkmnpqrstuvwxyz` (24 letters, no `l` and `o`), plus a
  check letter (Luhn mod 24), shown as `xxxx-xxxx-xxxx-xxxx`. That is about 68.8 bits.
- **The KDF:** `K0 = letters(15, ASCII) | 00` (the 15 random letters, without the check letter: 16 bytes),
  `B = tagMac(8) | "OEPL2KDF"`, then `K = AES(K, B) xor K`, 1024 times. The stretching adds about 10 bits of work.
- **The check letter** only catches typing errors before anything is sent. Older tags showed 15 letters without one;
  those codes are accepted as they are.
- **Tags that show digits only** (segmented displays) use 15 random digits and a Luhn check digit (mod 10),
  `dddd-dddd-dddd-dddd`: about 49.8 bits. The KDF is the same, over the 15 ASCII digits. A coordinator tells the two
  kinds apart by what is typed: letters only, or digits only. A tag with fewer than 16 places on its display shows the
  code on pages that alternate, each marked with its number. With the stretching, guessing such a code from a
  recorded join takes one GPU about two years; the prize is that one tag's key.
- **The code is the tag's own**, made at random when it is unpaired; it never travels over the air. Typing it into the
  coordinator is the user's proof of having the tag in hand.

## Sealed frames

Secured message types (0x40 and up) are `type | ctr(4) | ciphertext | MIC(8)`:
- AES-CCM with M = 8 (8-byte MIC) and L = 2.
- nonce = `sender mac(8) | ctr(4, LE) | keyId(1)`.
- AAD = the MAC header + type + ctr.

Plain types (below 0x40) carry nothing secret, and each is either harmless to forge (JOIN_REQ, DISCOVER), or bound
to something only the tag and AP know (ACK, PART_AUTH: see below).

## Freshness and replay protection

- **Tag side:** every AP answer echoes the counter of the tag request it answers (REPLY, PART, AP_HERE, ASSOC_ACK).
  PART_AUTH and JOIN_ACCEPT are bound to an image id or pairing key that is never reused. A tag therefore never needs
  to track AP counters.
- **AP side:** the AP accepts a tag counter only if it is above the last one it saw. That value is seeded by the
  coordinator (TAG_SET `lastCtr`), so an AP that rebooted can't be replayed to.
- **Tag counters:** `epoch << 16 | n`. The epoch goes up at every boot and is kept in non-volatile memory; when n
  wraps, the tag moves to a new epoch.
  - **Stored before use:** before it sends anything under a key in a new epoch, a tag MUST have stored that epoch (or
    a higher one) and read it back. If it can't, it MUST NOT send under that key, so a counter is never used twice.
  - **Used up:** when the epoch would pass 65535 (a reboot loop of 5 s gets there in about 4 days), or the epoch record
    is lost while the key survives, the tag MUST drop its key and ask to be paired again. Wrapping to 0 would reuse
    nonces, and the APs would refuse the lower counters anyway. A new key may start from any counter: the
    coordinator registers it with the APs.
  - **The pairing key too:** these rules cover every key the counter is used with: the tag key Ka and the key from
    the pairing code, which seals the JOIN frames with the same counter. Dropping a key drops the pairing code with it,
    so the next pairing shows a new code; an unpaired tag whose epoch restarts gets a new code as well.
  - **Order:** when dropping, delete the key and the code first and reset the epoch last, so a power loss in between
    never leaves an old key with a new count.
  - **Damaged storage:** a tag may skip ahead by more epochs than can have been lost; the APs accept any higher
    counter.
- **AP counters:** `session << 16 | n`. The coordinator hands out a new, never-reused 16-bit `session` on every link
  connection, and whenever the AP asks (EV_NEED_SESSION). At `n = 0xFF00` the AP asks for a new session, and at
  `0xFFFF` it stops sending secured frames until it has one. The AP needs no persistent state for this.

## The authenticated ACK

When an AP has nothing new for a tag it answers a check-in with a plain ACK instead of a sealed REPLY
([5. CHECKIN](05-checkin.md)):
- **The token** is the second half (bytes 8..15) of the check-in's CCM S0 block, `AES(Ka, 01 | nonce | 0000)`. The
  tag computed that block anyway: its first half masked the check-in's MIC.
- **Why it's safe:** only a holder of Ka can produce it, and the check-in's unique nonce binds it, so it can't be
  replayed. Revealing half of a PRF output block says nothing about the other half, the MIC mask.
- **What it saves:** the tag compares 8 bytes instead of decrypting and verifying a REPLY (about 5 AES blocks).
- **Why not an unauthenticated ack:** anyone could send one. The tag would believe it was connected, never fail
  over, and quietly miss its commands.

## Image data

- **Encrypted** images travel as PART frames, sealed under Ka like any secured frame.
- **Authenticated-only** images travel as PART_AUTH: plain data, with an 8-byte CBC-MAC per block under Kmac
  ([8. Images](08-images.md)). The tag checks every block before using it.
- Firmware and NFC content always travel authenticated.

## What is not covered

- JOIN_REQ and DISCOVER are visible on air: anyone can see that a tag wants to join, or is looking for an AP.
- A wrong-code counter in JOIN_REQ (`rejects`) is unauthenticated: forging it can only cancel a pairing attempt, which
  jamming could do anyway.
- Firmware images are not signed. The network trusts what the coordinator's owner installs; a tag only checks that
  an image fits its chip and build ([10. Firmware update](10-firmware-update.md)). This keeps the system open for new
  tags and own builds.
- The coordinator's web UI and API need a login or an API key, but run over plain HTTP: put it behind TLS when it is
  reachable from outside a trusted network.
