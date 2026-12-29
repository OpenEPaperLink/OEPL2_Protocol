# OEPL2: the protocol

**OEPL2** is a secure network protocol for e-paper tags: electronic shelf labels and other battery-powered displays. A
tag is paired once with a code shown on its own screen; from then on every frame is authenticated, pictures can be
encrypted, and several access points work together for range.

This repository is the home of OEPL2: the **protocol specification**, the **numbers** every implementation shares (as a
generated C header and Python module), the **feature table** of the tag firmwares, and the **user guide**.

Designed by **Jelmer Bruijn ([jjwbruijn](https://github.com/jjwbruijn))** and **Claude** (Anthropic). Jelmer also wrote
the original OpenEPaperLink protocol.

```
 tags  --IEEE 802.15.4, ch 15/20/25/26-->  access points  --USB / UART / TCP, PSK-sealed-->  coordinator  -->  web UI, API
```

## Start here

| I want to… | read |
|---|---|
| set up OEPL2 at home | [Getting started](docs/getting-started.md), then the [user guide](docs/README.md) |
| move my OpenEPaperLink tags to OEPL2 | [Moving tags from OEPL1](docs/oepl1-migration.md) |
| know what a tag can do | [Feature table](docs/features.md) |
| report a bug | [Troubleshooting and bug reports](docs/troubleshooting.md) |
| understand how it works | [Specification](spec/README.md), starting with the [overview](spec/01-overview.md) |
| make my own tag speak OEPL2 | [Making a new tag work with OEPL2](docs/porting-a-tag.md) |
| propose a protocol change | [CONTRIBUTING.md](CONTRIBUTING.md) |

## The parts

| repository | what |
|---|---|
| **OEPL2_Protocol** (here) | specification, shared numbers, feature table, user guide |
| [OEPL2_Coordinator](https://github.com/OpenEPaperLink/OEPL2_Coordinator) | the coordinator: keys, pictures, queues, web UI and API |
| [OEPL2_AP_Firmware](https://github.com/OpenEPaperLink/OEPL2_AP_Firmware) | access point firmware (ESP32-C6, ESP32-H2) |
| [Tag_FW_ZBS243](https://github.com/OpenEPaperLink/Tag_FW_ZBS243) | tag firmware for ZBS243 tags (OEPL M2 family) |
| [Tag_FW_88MZ100](https://github.com/OpenEPaperLink/Tag_FW_88MZ100) | tag firmware for 88MZ100 tags (7.5", 4.2") |
| [Tag_FW_nRF52811](https://github.com/OpenEPaperLink/Tag_FW_nRF52811) | tag firmware for Solum M3 tags with the nRF52811 (one build for every size; tested on the 4.3" and 2.2" BWR) |

## What makes it different

- **Pairing with a code on the tag's screen.** Each tag gets its own random key; each access point gets its own key per
  tag and never sees the tag key. One compromised tag or AP stays exactly that.
- **The access point answers the tags itself**, from keys and data the coordinator pushed in advance, so a tag's radio
  is on for only a few milliseconds per check-in.
- **Tags describe themselves**: screen, colours, image formats, features, refresh modes, firmware type. A new kind of
  tag needs no change to the coordinator.
- **Open:** firmware updates come from files or https sources, unsigned, so anyone can build for their own tags.

## The numbers

[definitions/oepl2.yaml](definitions/oepl2.yaml) holds every number of the protocol: message types, commands, TLV
types, feature and capability bits. [definitions/generate.py](definitions/generate.py) turns it into
[definitions/c/oepl2_defs.h](definitions/c/oepl2_defs.h) and [definitions/python/oepl2_defs.py](definitions/python/oepl2_defs.py),
and the feature table into [docs/features.md](docs/features.md). Firmware projects can include this repository as a
git submodule. See [definitions/README.md](definitions/README.md).

## License

- The specification, the documentation and the feature table: **[CC BY-SA 4.0](LICENSE)**. Share and adapt them, also
  commercially, with credit, under the same license.
- The [definitions](definitions/) (the YAML, the generator and the generated files): **[MIT](definitions/LICENSE)**, so
  that firmware under any license can include them. The copyright notice must stay in every copy.

See [AUTHORS.md](AUTHORS.md) for who made what.
