# 11. NFC content

Some tags have an NFC chip (an NTAG I2C) that a phone can read. The network can write NDEF content to it: a URL, text,
a contact card, Wi-Fi credentials, a phone number, an e-mail address, an SMS, a location, or an Android app record.

## Advertising it

- **Identify TLV 0D:** the chip's I2C address, how it is reached, and its block 0 (serial, lock bytes, capability
  container).
- **Features (TLV 0A):** bit 1 (chip present) and bit 7 (NFC content), set only when the chip was found at boot.
- **CHECKIN TLV 04:** cap `10` when the chip was found.

The coordinator offers NFC writing only when bit 7 and cap `10` are both there.

## Writing

1. **The coordinator** builds an NDEF message and wraps it as the NDEF area: `03 len message FE`.
2. **Transfer:** an ordinary IMAGE command with data type `E1`, always authenticated ([8](08-images.md)). The tag stages
   it (on the reference tags, in the OTA area of its external flash).
3. **The tag writes** it into user memory from block 1, 16 bytes at a time, reading each block back.
   - **Never past the NDEF area** the capability container declares (CC byte 2 × 8 bytes, whole blocks: 864 bytes on
     a 1k chip), so the lock and configuration blocks behind it can't be touched.
   - **A blank capability container** is written as the factory 1k value `E1 10 6D 00`. Byte 0 of block 0 (the I2C
     address when written) keeps its value.
4. **The result** comes once, in CHECKIN TLV 07: `status bytes(2)`; status 0 written and verified, 1 no chip, 2 chip
   did not answer, 3 read-back differs, 4 larger than the NDEF area, 5 transfer failed.
