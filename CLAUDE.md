# Notes for AI coding sessions (Claude and others)

This repository is the source of truth for the OEPL2 protocol. When you work on any OEPL2 implementation (tag firmware,
AP firmware, coordinator):

- **Numbers live in [definitions/oepl2.yaml](definitions/oepl2.yaml).** A new message type, command, TLV, feature bit or
  refresh flag is added there first, then `python3 definitions/generate.py`, then the spec chapter. Never invent a
  number in an implementation.
- **Feature parity:** a change that adds, changes or removes protocol behaviour in a tag firmware updates that
  firmware's cell in [features.yaml](features.yaml) (and regenerates docs/features.md) in the same piece of work. A new
  feature gets a row, with `no` for the other firmwares. Tell the user which other firmwares now lack it.
- **Capabilities, not versions:** the coordinator decides from what a tag advertises (identify formats, feature bits,
  CHECKIN caps, refresh modes), never from a version number.
- **Backward compatibility:** receivers skip unknown TLVs and options; keep it that way. A change that would break an
  older tag, AP or coordinator needs a protocol version discussion first (issue form "Protocol change").
- **Public repository:** no personal data (home paths, MAC addresses of anyone's tags, lab notes) in files or commits.
- **Style:** short sentences and plain words; the readers are international.
