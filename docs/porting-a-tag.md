# Making a new tag work with OEPL2

OEPL2 is made so that a new tag needs no change to the coordinator or the APs: the tag describes itself, and
everything else follows from that description. This page is the checklist for a firmware developer.

## What a tag must do

1. **Pairing** ([spec/04](../spec/04-tag-behaviour.md), [spec/02](../spec/02-security.md)): make a random code, show it
   with the MAC, send JOIN_REQ on the four channels, open JOIN_ACCEPT with Kp, store Kt and the network data in
   non-volatile memory that survives firmware updates.
2. **Crypto:** AES-128 (a hardware engine helps a lot), CCM with an 8-byte MIC, CBC-MAC for block MACs. Seal before the
   radio goes on and verify after it goes off, to keep radio time short.
3. **Counters:** `epoch << 16 | n`, with an epoch that rises at every boot and survives power loss.
4. **Scanning and checking in** ([spec/04](../spec/04-tag-behaviour.md), [spec/05](../spec/05-checkin.md)): DISCOVER,
   choose an AP, CHECKIN with only the new TLVs, accept REPLY or the 8-byte ACK token, sleep for the interval.
5. **The identify packet** ([spec/07](../spec/07-identify.md)): at least size (03), layout (04), colours (05), formats
   (06), transfer limits (07), OTA type (08, with your chip and build) and features (0A).
6. **Images** ([spec/08](../spec/08-images.md)): BLOCK_REQ at your own pace, PART and PART_AUTH with block MACs,
   BLOCK_WAIT, and at least one image format. Raw 2bpp is the simplest; zlib saves a lot of air time if you have the
   RAM for its window.
7. **Commands** ([spec/06](../spec/06-commands.md)): at least IMAGE, UNPAIR, REBOOT, IDENTIFY and SCAN, with the
   delivery rules (acknowledge with TLV 14; never twice).

## What a tag should do

- **Firmware updates** ([spec/10](../spec/10-firmware-update.md)): the `OEPL2-FW/<build>/<version>` marker in the
  image, the checks, a low-battery refusal, and keeping the pairing.
- **Battery:** TLV 10, the low-battery flag, and the low-battery guard.
- **Lost network:** the no-signal icon, and power-save after a long time without an AP.
- **Refresh modes**, **MEASURE**, **REDRAW**, **NFC**, **buttons**: whatever the hardware can do, advertised in the
  identify packet.

## Your chip and your releases

- **A new chip** needs nothing in the coordinator (2.7.1 and later): send FW_MAX (identify TLV 18), the largest image
  your tag takes. The coordinator checks any chip's image by its marker, its build and that size
  ([spec/10](../spec/10-firmware-update.md)); it only adds checks of its own for the chips it knows.
- **Versions:** pick a range for your chip (the existing ones use `00xx`, `01xx`, `02xx`, `04xx`); versions are only
  compared within one chip and build.
- **Releases:** publish a `manifest.json` next to your files ([spec/10](../spec/10-firmware-update.md#release-manifest)),
  and put its URL (or your repository's) in identify TLV 09. Coordinators then find your updates without knowing
  about your tag in advance.

## Lessons from the ports

What the existing ports found. Each of these was a real bug on a real tag.

- **Find your panel's lowest voltage** (a bench supply or a PPK2, a new picture per step). Set the low-battery guard's
  empty limit above it, with room for the refresh current. The guard measures with the radio on, and a refresh draws
  more. The EFR32xG22 2.9" panel refreshes normally at 1.99 V. At 1.93 V its black turns grey, its red pale, and BUSY
  never clears. Its SoC and flash kept working lower.
- **Give every busy wait a real limit.** A panel that never clears BUSY (a low supply, a loose flex) must not hang the
  tag: give up, reset or switch off the panel, and carry on. A controller left stuck can need a power cut of many
  seconds to recover.
- **Sleep in every wait**, the guard's wait for a new battery included, also outside your main loop step. Check what
  your power manager's "may I sleep?" hook says there. Check with a current meter, or by sampling the PC (a Cortex-M
  DWT PCSR read doesn't halt the core): an empty tag should be in WFI, not spinning.
- **Ignore extra wakes by sleeping on.** A button bounces, its release is another edge, and a phone's NFC field
  switches on and off. If each edge ends the sleep, each one sets off a check-in.
- **Free the display's working memory before a transfer.** Drawing a zlib picture needs a window per stream. If the
  display code keeps its items until the next draw, the next block buffer may not fit.
- **Report what you refuse.** An acknowledged command that the tag doesn't carry out (a LED pattern on a low battery)
  needs its state in the same check-in (TLV 0A state 3). Otherwise the coordinator shows it as running.
- **Make power-cut tests real.** Capacitors keep a tag running for seconds after "power off", and some debug probes
  don't cut power at all when not connected. Check that the supply reaches 0 V before calling the test done.

## Testing

- **The coordinator's web UI** shows everything your tag sends: in expert mode the identify packet and every field of
  the last check-in. Unknown TLVs are shown as `tlv_<n>`.
- **The debug bundle** (on the tag's page) gives you all of it in one file.
- **The feature table:** add a column for your firmware to [../features.yaml](../features.yaml) in a pull request, so
  people can see what your tag can do.
