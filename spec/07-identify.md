# 7. Identify

A tag describes itself in one TLV list, the **identify packet**. The coordinator converts pictures and decides what
to offer from it alone: no table of tag types is needed, and a new kind of tag works without a coordinator change.

## Sending it

- **Parts:** the list is split into parts of at most 80 bytes, up to 8 parts. Each goes as its own sealed ASSOC frame
  (`idx total data`).
- **Acknowledgement:** after the last part the AP answers ASSOC_ACK with the mask of the parts it has; the tag resends
  what is missing, up to 3 rounds.
- **When:** after the tag chooses an AP (at boot, after a scan that changed AP, after USE_AP), and on the IDENTIFY
  command.
- **Forwarding:** the AP forwards the complete list to the coordinator (EV_ASSOC).

## TLVs

| type | len | content |
|------|-----|---------|
| 01 | 1 | OEPL hardware type (as in OEPL1); only a fallback for the coordinator |
| 02 | 2 | firmware version |
| 03 | 4 | `width(2) height(2)`: the picture as the user sees it |
| 04 | 4 | buffer layout: `rotation bitOrder planes oneIsInk`. rotation: quarter turns from the picture into the buffer (OEPL `rotatebuffer`, see [8. Images](08-images.md#buffer-layout)); bitOrder 0 = MSB first; planes; oneIsInk 1 = a set bit means ink |
| 05 | 1 + 3n | colours in plane-index order: `n`, then `R G B` per colour. Index 0 is the paper colour |
| 06 | 2-3 | image formats: bit0 raw 1bpp, bit1 raw 2bpp, bit2 G5, bit3 zlib; optional third byte: the largest zlib window the tag inflates, as wbits (9..15). The coordinator sends zlib only when that byte is present |
| 07 | 5 | transfer: `maxBlockShift maxPartSize burst minGapQ rxBuffers` ([8](08-images.md)) |
| 08 | n | OTA image type (string) `oepl2-<chip>-<build>`, e.g. `oepl2-zbs243-M2_ZBS_29_SSDVAR_BWR`. The chip selects the coordinator's firmware checks ([10](10-firmware-update.md)) |
| 09 | n | OTA URL (string): where to look for newer firmware for this tag ([10](10-firmware-update.md#where-firmware-comes-from)) |
| 0A | 2 | features, see below |
| 0B | n | build name (string) |
| 0C | 4 | external flash (EEPROM) size in bytes |
| 0D | 2 or 18 | NFC chip: `addr how [block0(16)]`; how 1 hardware I2C, 2 and 3 bit-banged; block 0 holds the serial, lock bytes and the capability container (bytes 12..15) |
| 0E | 2 | G5: the most colour changes one line may have; the coordinator sends a picture with a busier line in another format |
| 0F | 2 + 9n | refresh modes ([9](09-refresh-modes.md)); without it, mode 0 only |
| 10 | 2 | buttons: bit i = the tag has button i+1 (numbering as CHECKIN TLV 05); without it, feature bit 0 is all that is known |
| 11 | 3 or 8 | LED: `colours maxOn maxFlashes [wake lit red green blue]`; colours bit0 red, 1 green, 2 blue; maxOn the longest flash in ms; maxFlashes the most flashes per pattern. It means "takes the LED command" ([6](06-commands.md#led-patterns)); feature bit 2 stays informational. The optional 5 bytes are the LED's energy model, see below |
| 12 | 3 | power: `sleep(1) checkin(2)`: the tag's sleep current in 0.1 µA, and the charge of an ordinary check-in in 0.1 µC. Lets the coordinator show what the tag itself uses |
| 13 | 3-4 | bootloader: `state version(2) [lastResult]`; state 0 current, 1 an update is possible (BOOT_UPDATE), 2 a bootloader the firmware doesn't know, 3 an update was cut short (the stub: no firmware updates until BOOT_UPDATE finishes it); version of the bootloader the firmware carries; lastResult of the last BOOT_UPDATE ([6](06-commands.md#bootloader-update)) |
| 14 | n | setup report, in setup mode only: sub-TLVs STOCK and USED ([14](14-setup.md)) |
| 15 | n | label: `model 00 typeName` from the infopage's label block, ASCII ([14](14-setup.md)) |
| 16 | 1-21 | `max name`: the most characters of a name the tag keeps (16 to 20), then its name, printable ASCII, empty when it has none ([6](06-commands.md#the-tags-name)). Sent by every tag with feature NAME |
| 17 | n | segmented display: `version(=1) digits icons groups`, then per group `first count kind dotIcon dotAfter oneIcon` (kind 0 large, 1 small, 2 smallest; dotIcon the icon that is the group's decimal point, after digit dotAfter of the group; oneIcon a "1" in front of the group; FF none), then the icon names, ASCII, comma-separated. Icon `bg` is the background: set, the background is black and clear segments show white. A tag with TLV 17 and no TLV 03 has no pixels: the coordinator offers no pictures |
| 18 | 4 | FW_MAX: the largest firmware image (bytes) the tag takes. Every tag that takes firmware updates should send it; a tag of a chip a coordinator doesn't know must, or it gets no firmware (the coordinator has no other way to know its limit). A coordinator sends no bigger image, and sends firmware to a tag without external flash only when it reports FW_MAX (the segmented tag: 0x7C00) ([10](10-firmware-update.md)) |
| 19 | 2 + 9n | battery: `current entryLen`, then per type the tag takes (type 0 first) `type capacity(2) low(2) noUpdate(2) empty(2)`: capacity in mAh (0 unknown), the thresholds in mV as the tag measures them (at rest or with the radio on: the tag's choice): low (the low-battery icon), noUpdate (no firmware updates), empty (it stops using the radio). entryLen is 9 now; receivers skip extra bytes. It means "takes the BATTERY command" ([6](06-commands.md#battery-type)) |
| 1A | 5 + 3n | energy: `perKB(2) image(2) n`, then n × `mode refresh(2)`: the charge of receiving a picture per KB on air, in µC; of an image besides its bytes and its refresh (decoding, storing), in µC; of a refresh in mode `mode` (as in TLV 0F; 0 for a tag without TLV 0F), in 0.1 mC. A mode it doesn't list is not known. See below |

**New TLVs** (free: 0x19 and up) need no protocol change: the coordinator keeps unknown types as they are. Register the
number in [../definitions/oepl2.yaml](../definitions/oepl2.yaml) first.

## Features (TLV 0A)

| bit | feature | what the coordinator does with it |
|---|---|---|
| 0 | button | (informational; TLV 10 says which buttons) |
| 1 | NFC chip present | set only when the chip was found at boot |
| 2 | LED | (informational; identify TLV 11 says whether the coordinator can drive it) |
| 3 | RF wake | (informational; CHECKIN TLV 04 has the switch state) |
| 4 | temperature | |
| 5 | battery sense | |
| 6 | REDRAW command | offers *Redraw* |
| 7 | NFC content | offers NFC writing (also needs CHECKIN cap `10`: the chip was found) |
| 8 | MEASURE command, CHECKIN TLV 08 | offers *Measure battery* |
| 9 | STORAGE command | offers *Storage mode* ([6](06-commands.md#storage-mode)) |
| 10 | BOOT_UPDATE command | offers *Update bootloader* (with a warning) when TLV 13 says an update is possible |
| 11 | DIAG command | offers *Show diagnostics* ([6](06-commands.md#diagnostics-screen)) |
| 12 | LABEL command | offers *Add label info…* while the tag reports no label ([14](14-setup.md)) |
| 13 | NAME command, TLV 16 | sends renames to the tag, takes the tag's name when it has none ([6](06-commands.md#the-tags-name)) |
| 14 | SEGMENTS command, TLV 17 | offers segment content instead of pictures |

**Features are advertised, never inferred.** The coordinator offers a command or a data type only when the tag says it
has it (formats in TLV 06, feature bits, CHECKIN caps, refresh modes). Version numbers mean nothing across chips. The
one exception is old ZBS243 firmware from before a feature bit existed, which the coordinator judges by version.

## Energy estimates (TLV 11 bytes 3..7, TLV 12, TLV 1A)

A tag can say what its LED and its own operation cost, measured by its maker, so the coordinator can estimate the
battery cost of an LED pattern without knowing the tag:
- **wake:** the charge per flash or dark pause for waking up, in 10 nC;
- **lit:** the current while a flash lasts besides the LEDs, in 50 µA;
- **red, green, blue:** each LED's current at level 15, in 50 µA.

For levels r, g, b (0..15) and a flash of `on` ms (mA × ms = µC):

```
flash_uC   = wake × 0.01 + on × 0.05 × (lit + red × r²/225 + green × g²/225 + blue × b²/225)   (a dark flash: wake × 0.01 only)
average_uA = Σ flash_uC / (Σ (on + pause) in s)
mAh/year   = average_uA × 8.766
baseline_uA (TLV 12) = sleep × 0.1 + checkin × 0.1 / interval_s
```

These are estimates: the reference measurement fitted 34 flashes within 6 % on one tag at 3.0 V.

With TLV 1A the coordinator can also say what pictures cost, and with a capacity from TLV 19 how long a battery
lasts:

```
picture_uC = image + perKB × KB_on_air + refresh(mode) × 100
average_uA = baseline_uA + pictures_per_day × picture_uC / 86400 + LED patterns
days       = capacity_mAh × 1000 / average_uA / 24
```

All of it is measured by the tag's maker at room temperature on a lab supply. Real cells give less: coin cells
sag under the refresh's current pulses and in the cold, and self-discharge adds up over years. A coordinator shows
the result as an estimate, in months rather than days.

## Chips

TLV 08's `<chip>` selects how the coordinator checks a firmware image before sending it:

| chip | tags |
|---|---|
| `zbs243` | Solum ZBS243-based tags (OEPL M2 family); also the default when TLV 08 is missing |
| `88mz100` | Marvell 88MZ100-based tags (7.5", 4.2") |
| `nrf52811` | Solum M3 family (Nordic nRF52811) |

A new chip needs one entry in the coordinator's firmware checks; everything else comes from the identify packet.
