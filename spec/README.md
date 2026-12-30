# OEPL2 protocol specification

Protocol version 2, revision 3 (several access points, each on its own channel).

| chapter | what |
|---|---|
| [1. Overview](01-overview.md) | the three parts, and why the access point answers the tags itself |
| [2. Security](02-security.md) | keys, pairing KDF, sealing, replay protection, the authenticated ACK |
| [3. Radio and messages](03-radio.md) | channels, MAC framing, every tag <-> AP message |
| [4. Tag behaviour](04-tag-behaviour.md) | pairing, scanning, checking in, fail-over, lost network, low battery |
| [5. CHECKIN](05-checkin.md) | the check-in: flags and TLVs, ACK or REPLY, size |
| [6. Commands](06-commands.md) | what a REPLY can ask a tag to do, and the delivery rules |
| [7. Identify](07-identify.md) | how a tag describes itself: size, colours, formats, features, OTA type |
| [8. Images and transfers](08-images.md) | BLOCK_REQ, parts, block MACs, BLOCK_WAIT, image data types, buffer layout |
| [9. Refresh modes](09-refresh-modes.md) | how a tag describes its display refresh modes, and how one is chosen |
| [10. Firmware update](10-firmware-update.md) | over-the-air updates, image checks per chip, release manifests, compatibility |
| [11. NFC content](11-nfc.md) | writing NDEF content to a tag's NFC chip |
| [12. Coordinator <-> AP link](12-ap-link.md) | transport, secure channel, messages, AP behaviour |
| [13. OEPL1 bridge](13-oepl1-bridge.md) | seeing OEPL1 tags and moving them to OEPL2 |
| [14. Setup mode](14-setup.md) | draft: setting up a tag without a working infopage (M3 wizard) |

All numbers are also in machine-readable form in [../definitions/oepl2.yaml](../definitions/oepl2.yaml), with a
generated C header and Python module. Which tag firmware implements what: [../docs/features.md](../docs/features.md).

## Conventions

- Numbers in tables are hexadecimal unless they have a unit. `ctr(4)` is a 4-byte field; fields are little-endian
  unless stated otherwise.
- `a | b` is concatenation. `AES(K, x)` is AES-128 encryption of one block.
- "Tag fw >= 0012" style notes say from which firmware version a reference implementation did something; they
  matter only for that implementation. A new implementation follows the current text.
- MUST, SHOULD and MAY are used in their usual meaning where precision matters; elsewhere the text describes what the
  reference implementations do.

## Extending the protocol

Most of the protocol is made to grow without breaking anything:
- **TLVs everywhere:** CHECKIN, identify, and the options of IMAGE/REDRAW are TLV lists; every receiver skips types it
  doesn't know. A new field is a new type number, sent only by those who have it.
- **Feature bits instead of versions:** a tag says what it can do (identify TLV 0A, formats, caps, refresh modes); the
  coordinator never infers features from a firmware version.
- **New commands** get the next free number; the AP passes command bytes on without looking inside.

A change is proposed as an issue in this repository (template "Protocol change"), and lands here before any
implementation ships it: numbers in [definitions/oepl2.yaml](../definitions/oepl2.yaml), text in the chapter, and a
row in [features.yaml](../features.yaml). See [CONTRIBUTING.md](../CONTRIBUTING.md).
