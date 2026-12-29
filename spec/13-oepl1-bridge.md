# 13. OEPL1 bridge

Just enough of the original OpenEPaperLink protocol (OEPL1) for OEPL2 APs to see OEPL1 tags and move them to OEPL2 with
an OEPL1 firmware update. It is kept separate in every implementation, so it can be removed once no OEPL1 tags are left.

## Listening and answering

OEPL1 tags use PAN `0x4447`. The coordinator's switch "Show OEPL1 tags" (OEPL1_CFG) sets what APs do:
- **Off (default):** the APs only listen. Nothing is kept or shown, and OEPL1 tags see no AP.
- **On:** the APs answer OEPL1 pings (PONG) and check-ins ("no data, check in again in 5 minutes"). Tags that lost
  their OEPL1 AP associate and send full check-ins: board type, firmware, battery. The coordinator lists them, with a
  *Migrate to OEPL2* button where it has an OEPL2 build for the board.

APs report OEPL1 traffic with EV_OEPL1 (`tag type rssi lqi channel payload`; type E5 check-in, E3 short check-in,
ED ping), at most once per tag per 10 s (check-ins) or 60 s.

**Timing for ZBS243 tags:** an OEPL1 ZBS243 that asked for an ACK waits out the ACK time before it really listens, and
loses a frame that starts arriving earlier. An AP therefore holds every reply to an ACK-requesting OEPL1 frame until
0.95 ms after reception, and sends it without CCA.

## Migration

1. **The image:**
   - **ZBS243:** the OEPL2 image of the board's build, with the OEPL1 board magic `0xdeadd0d0beefcafe + hwType`
     (little-endian) written into the 8 bytes an OEPL2 build leaves blank at offset 0x8B.
   - **Solum M3 (nRF52811):** the OEPL2 image unchanged (0x8B is inside its vector table). OEPL1 M3 firmware checks
     only the MD5, so the coordinator's nrf52811 image check and build name are the only guard.
   - `dataVer` = the first 8 bytes of the image's MD5.
2. **The offer:** every AP offers it (OEPL1_OFFER) in its reply to the tag's next check-in (OEPL1 type 3, firmware).
3. **The transfer:** the tag fetches 4 KB blocks. A block the AP has goes out 20 ms after the BlockRequestAck (pleaseWait
   15 ms); one it doesn't have is first fetched from the coordinator (EV_OEPL1_NEED / OEPL1_DATA, pleaseWait 140 ms);
   the next block is fetched ahead. One transfer at a time, and OEPL2 tags are still answered in between.
4. **Apply:** after XferComplete the tag checks the MD5 (and on the ZBS243 the board magic), applies the image and boots
   OEPL2 with the same MAC.
5. **After the boot:** a real OEPL1 tag boots unpaired. The coordinator told the APs to expect its JOIN_REQ even with
   pairing closed (JOIN_SET mode 0), and lists it with a note and the pairing pop-up. A tag that had OEPL2 before keeps
   its key and checks in again.

No battery limit is applied: OEPL1 firmware's battery reading isn't reliable, and the coordinator shows it as
approximate. Which boards can migrate is listed in the coordinator's documentation.
