# Changelog

Changes to the protocol. Implementations have their own changelogs.

## Protocol 2, revision 3

The first public version. Since revision 3 every change below has been an extension (no version change):

- **Several APs**, each on its own channel; tags choose by scanning (both directions' signal) and fail over.
- **CHECKIN 0x57**: only the TLVs that are new; an authenticated 8-byte ACK when there is nothing new. The first
  CHECKIN (0x51) is retired.
- **Identify packet**: size, layout, colours, formats, transfer limits, OTA type and URL, features, build, EEPROM, NFC,
  G5 line limit (TLV 0E), refresh modes (TLV 0F), buttons (TLV 10).
- **Images**: raw 2bpp, G5 and zlib (with the tag's window size), authenticated or encrypted, BLOCK_WAIT while the AP
  fetches; buffer rotations 0–3.
- **Commands**: IMAGE, UNPAIR, REBOOT, CHANNEL, USE_AP, IDENTIFY, SCAN, SET_MAC, RF_WAKE, REDRAW (with icons and
  refresh options), MEASURE.
- **CHECKIN TLVs** up to 14, including battery under load and power state (08), the refresh that ran (09), and which
  button woke the tag (05, third byte).
- **LED patterns**: command 12, identify TLV 11, CHECKIN TLV 0A.
- **Channel measurement**: SCAN / EV_SCAN, energy and foreign 802.15.4 traffic per channel, for choosing a quiet channel (spec/12).
- **AP claiming**: CLAIM / CLAIM_OK sets an AP's link PSK over any link by X25519, only without a PSK and in the first 10 minutes after power-on (spec/12).
- **Tag counters**: an epoch is stored before use; a used-up or lost epoch drops the key (spec/02).
- **Refresh modes**: tags describe their display refresh modes with flags (clears, flashes, differential, rectangle,
  weak colours, keeps other inks, experimental, unbalanced, shadows); a tag-side burn-in limit.
- **Firmware updates** over the air, with image checks per chip (zbs243, 88mz100, nrf52811), a release manifest format
  and compatibility rules.
- **NFC content** for tags with an NFC chip.
- **Coordinator <-> AP link**: SLIP over USB/UART/TCP, a PSK-sealed channel, per-block image fetching with a chunk cache,
  keys on demand, AP firmware updates over the link with rollback, statistics (including dropped link frames).
- **OEPL1 bridge**: seeing OEPL1 tags and moving them to OEPL2 over the air.
- **The tag's own name** (spec/06): command 18 NAME, identify TLV 16 `max name`, feature bit 13; kept on the tag,
  shown on its status screens, never sent unencrypted.
- **Segmented displays** (spec/06, /07, /02, /10): command 19 SEGMENTS, identify TLV 17 (the display's digits, groups
  and icons) and feature bit 14; pairing codes of 16 digits (15 and a Luhn check digit) for tags that show digits
  only; identify TLV 18 FW_MAX for tags that stage firmware in internal flash.
- **A new tag type needs nothing new in the coordinator** (spec/07, /10): every tag that takes firmware should send
  FW_MAX (one of a chip a coordinator doesn't know must); a coordinator checks any chip's image by its marker, its
  build and FW_MAX, and only adds its own checks for the chips it knows.
- **docs/porting-a-tag.md:** a new chip needs nothing in the coordinator (FW_MAX); lessons from the ports (low
  voltage, busy waits, sleeping while waiting, wake edges, memory before transfers, refusals, power-cut tests).
- **CHECKIN TLV 08** (spec/05) also comes from tags without feature MEASURE that have the low-battery guard
  (EFR32xG22).
- **Data type 20, raw 1bpp** (spec/08): the black plane only, for tags that report format bit 0. It was in use
  (ZBS243, EFR32xG22) but missing from the table.
- **Setup mode** (spec/14, draft): key id 3, the setup code and MAC prefix, command 16 SETUP with its ops, CHECKIN TLV
  0B, identify TLV 14 SETUP_REPORT (STOCK, USED), JOIN_REQ flag SETUP; the OEPL2 *display block* (infopage 0x50) for
  types the firmware doesn't know.
- **Label block** (infopage 0x60, write-once): the label's model code and a short type name; command 17 LABEL,
  identify TLV 15 MODEL, feature bit 12, JOIN_REQ flag MODEL (an AP forwards 32 bytes of a JOIN_REQ since AP 0310).
- **Storage mode** (command 13 STORAGE, feature bit 9): confirm, forget the pairing, blank the screen, sleep until
  power-off; the coordinator forgets the tag at the confirmation (spec/06).
