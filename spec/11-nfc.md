# 11. NFC content

Some tags have an NFC chip that a phone can read. The network can write NDEF content to it: a URL, text, a contact
card, Wi-Fi credentials, a phone number, an e-mail address, an SMS, a location, or an Android app record.

## Advertising it

- **Identify TLV 0D:** `addr how [block0(16)]`: the chip's I2C address, how it is reached, and (for chips that have
  one) its block 0 with the serial, lock bytes and capability container.
- **Features (TLV 0A):** bit 1 (chip present) and bit 7 (NFC content), set only when the chip was found at boot.
- **CHECKIN TLV 04:** cap `10` when the chip was found.

The coordinator offers NFC writing only when bit 7 and cap `10` are both there. It works out the room for content from
TLV 0D:

| chip | how it shows | room for the NDEF area |
|---|---|---|
| NTAG I2C (NFC Forum type 2) | long form, with block 0; CC byte 0 = `E1` | CC byte 2 × 8 bytes, in whole 16-byte blocks (864 bytes on a 1k chip) |
| 3ALogics TNB132M (NFC Forum type 3, FeliCa), Solum M3 | short form, address `30` | 820 bytes: a message of at most 816 bytes |

## Writing

1. **The coordinator** builds an NDEF message and wraps it as the NDEF area: `03 len message FE` (a message of 255 bytes
   or more has the 3-byte length `FF hi lo`). The format is the same for every chip; the tag converts it for its chip.
2. **Transfer:** an ordinary IMAGE command with data type `E1`, always authenticated ([8](08-images.md)). The tag stages
   it (on the reference tags, in the OTA area of its external flash).
3. **The tag writes** it to its chip and reads it back.
   - **Type 2 (NTAG):** into user memory from block 1, 16 bytes at a time. Never past the NDEF area the capability
     container declares, so the lock and configuration blocks behind it can't be touched. A blank capability container
     is written as the factory 1k value `E1 10 6D 00`; byte 0 of block 0 (the I2C address when written) keeps its value.
   - **Type 3 (TNB132M):** the tag unwraps the area and stores the message the type 3 way.
4. **The result** comes once, in CHECKIN TLV 07: `status bytes(2)`; status 0 written and verified, 1 no chip, 2 chip
   did not answer, 3 read-back differs, 4 larger than the room on the chip, 5 transfer failed.
