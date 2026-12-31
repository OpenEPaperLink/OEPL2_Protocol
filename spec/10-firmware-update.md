# 10. Firmware update

## Over the air

A firmware image travels as an ordinary IMAGE command ([8](08-images.md)): data type `F1`, always authenticated
(block MACs under Kmac), optionally with the force flag `04`.

1. **Check at the coordinator** (per chip, below), and that the image carries the marker
   `OEPL2-FW/<build>/<version>\0`, with `<version>` as 4 hex digits (a `0x` prefix is accepted). The build must equal the build the tag identified
   with (identify TLV 0B), unless forced.
2. **Transfer:** the tag fetches the image into a staging area (on the reference tags: external flash); the screen
   keeps its picture.
3. **Check at the tag:** it MUST check that the image fits its chip (reset vector or vector table) and carries the
   marker, and that the build is its own unless forced.
   - Same build and same version: "already running" (acknowledged, not applied). With the force flag a tag MAY install
     it again.
   - Anything else is refused: CHECKIN flag `20`.
   - Also refused on a low battery: an update that rewrites the flash and loses power halfway may leave the tag for a
     programmer. Tags with feature MEASURE refuse while CHECKIN TLV 08 state is 1 or 2, and the coordinator then refuses
     to queue the image at all.
4. **Report and apply:** the next check-in acknowledges the command with flag `10` ("applying"); then the tag applies
   the image and boots it. Pairing and settings MUST survive.
5. **Done:** the coordinator considers it done on the acknowledgement, or when the tag reports the new version.

## Image checks per chip (coordinator)

**Every image**, whatever the chip: the `OEPL2-FW/<build>/<version>` marker, the build matching the tag's (identify
TLV 08 `oepl2-<chip>-<build>`), and at most the tag's FW_MAX (identify TLV 18). That is all a coordinator needs for
a chip it doesn't know: a new tag type needs nothing new in the coordinator. The tag checks the image itself before
it applies it (CRC, its own start vector). For the chips below a coordinator checks more, and uses these limits for
tags that send no FW_MAX (firmware older than the TLV):

| chip | size | image |
|---|---|---|
| `zbs243` | 256 .. 0xFC00 bytes | 8051 code; starts with LJMP (`02`) |
| `88mz100` | 1 KB .. 0x2FFE0 bytes | a plain Cortex-M image (the tag adds the boot ROM header). Word 0 (SP) is 4-byte aligned in 0x20100000..0x20128000. Word 1 (reset) is odd and in 0x100000 .. 0x100000 + min(size, 0x28000): code runs from RAM at that alias, and a file system may follow the code |
| `nrf52811` | 8 KB .. 0x2C000 bytes | a plain image linked at 0x4000, above the tag's 16 KB bootloader. Word 0 (SP) is 4-byte aligned in 0x20000004..0x20006000. Word 1 (reset) is odd and in 0x4000 .. 0x4000 + size |

The APs carry images up to 1 MB; their chunk cache refills on demand, so an image needn't fit in it.

**Tags without external flash** (the segmented ZBS243 tag) stage the new image in internal flash behind the running
one, check it completely (every block, CRC, start vector, build name, battery), then copy it over with a resumable
copier: a power loss during the copy restarts it, except during the two writes of the first page. They report the
largest image they take in identify TLV 18 FW_MAX (0x7C00 on the segmented tag), and get no bigger one.

## Versions

- **Tag firmware:** 2 bytes, written as 4 hex digits (`001E`, `010C`). Each chip has its own range by convention
  (zbs243 `00xx`, 88mz100 `01xx`, nrf52811 `02xx`); versions are only compared within one chip and build.
- **AP firmware:** 2 bytes, 4 hex digits (`030C`), with its own marker `OEPL2-AP/<chip>/<link>/<version>`.
- **Coordinator:** semantic versioning (`2.1.0`).

## Where firmware comes from

The coordinator can take firmware from:
1. **A file** the user uploads (always possible, for own builds).
2. **Release sources** set in the coordinator: a GitHub repository (its releases' assets), a manifest `.json` URL, or
   a `.bin` URL. The official repositories are the defaults.
3. **The tag itself:** identify TLV 09 can carry a URL (a manifest or a repository) for that tag's firmware. This lets
   anyone make a compatible tag whose updates the coordinator finds without a coordinator update.

Rules for the coordinator:
- **https only** for anything fetched.
- **A URL from a tag supplies firmware for that tag's own OTA type only**, and the image must pass the chip check.
- **The user approves each new domain once** before the first fetch, since fetching tells that server the user's
  address.
- **Nothing installs by itself:** the coordinator shows "update available", and the user starts it.
- **No signatures are required:** the network stays open for own builds and other people's tags. A tag key is per tag,
  so a tag running bad firmware is one compromised tag, not a compromised network.

A coordinator downloads tag firmware only for the builds its network uses (its paired tags, and OEPL1 tags it could
move to OEPL2), and checks its sources once a day unless the user turns that off.

## Release manifest

A release publishes its files and a `manifest.json` next to them:

```json
{
  "schema": 1,
  "files": [
    {
      "url": "oepl2-zbs243-M2_ZBS_29_SSDVAR_BWR-001E.bin",
      "sha256": "…",
      "size": 59211,
      "kind": "tag",
      "chip": "zbs243",
      "build": "M2_ZBS_29_SSDVAR_BWR",
      "ota_type": "oepl2-zbs243-M2_ZBS_29_SSDVAR_BWR",
      "version": "001E",
      "requires": {"protocol": 2, "coordinator": "2.2.0", "ap": "030A"}
    }
  ],
  "notes": "the changes in this release (from CHANGELOG.md)"
}
```

- `url` is relative to the manifest, or absolute (https).
- **File names:** tag files are named `oepl2-<chip>-<build>-<VERSION>.bin` (VERSION as 4 upper-case hex digits), AP
  files `oepl2-ap-<chip>-<link>-<version>[-full].bin`. A GitHub release without a manifest is read by these names.
- `kind` is `tag` or `ap`. AP files carry `chip` (`c6`, `h2`, …), `link` (`usb`, `uart…`), `version`, and
  `"full": true` for an image that goes to a blank device from address 0.
- `requires` is optional. Each key is a minimum: the protocol version, the coordinator version, and the AP firmware
  version every AP needs before tags can use this release.
- The older AP manifest, `{"files": [{"url", "sha256"}]}`, stays valid: what is missing is read from the file itself.

## Compatibility

- **Updates the coordinator can't support are not offered** (tag firmware, done): a file whose `requires.coordinator` is newer than the
  running coordinator is listed with "needs coordinator x.y". One whose `requires.ap` is newer than an AP shows
  "update the APs first".
- **Before a coordinator update** (planned): a coordinator release's manifest can carry
  `"supports": {"protocol": [2], "ap": "0305", "tag": {"zbs243": "0006", "88mz100": "0100"}}` (oldest versions it
  still works with). The coordinator lists the APs and tags it runs that fall outside, before the user updates.
- Feature bits still decide everything else: these limits are only for real breaks, such as a new protocol version.
