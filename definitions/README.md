# Definitions

Every number of the OEPL2 protocol, in one place: [oepl2.yaml](oepl2.yaml). The generator turns it into:

| file | for |
|---|---|
| [c/oepl2_defs.h](c/oepl2_defs.h) | C firmware (tags, APs): `OEPL2_MSG_CHECKIN`, `OEPL2_FEAT_MEASURE`, `OEPL2_CI_TLV_POWER`, … |
| [python/oepl2_defs.py](python/oepl2_defs.py) | Python (the coordinator, tools): `MSG_CHECKIN`, `FEAT_MEASURE`, …, plus `<GROUP>_NAMES` tables |
| [../docs/features.md](../docs/features.md) | the feature table, from [../features.yaml](../features.yaml) |

## Using them

Add this repository as a submodule and include the generated file:

```sh
git submodule add https://github.com/OpenEPaperLink/OEPL2_Protocol.git protocol
```

```c
#include "protocol/definitions/c/oepl2_defs.h"
if (features & OEPL2_FEAT_MEASURE) { ... }
```

```python
import sys; sys.path.insert(0, "protocol/definitions/python")
import oepl2_defs as d
if body[0] & d.CI_BOOT: ...
```

## Changing them

1. Edit [oepl2.yaml](oepl2.yaml): a new entry in its group, with a `value` and a `doc` (quote the doc when it holds a
   comma or a colon). The generator refuses a duplicate value or an unknown key.
2. `pip install pyyaml`, then `python3 definitions/generate.py`.
3. Describe it in the right chapter of [../spec/](../spec/README.md), and add or update the row in
   [../features.yaml](../features.yaml).
4. Commit all of it in one pull request. CI runs `python3 definitions/generate.py --check` and fails when a generated
   file is out of date.

The existing implementations still carry their own copies of these numbers; they move to this file one by one. Until
then this file and the spec are the reference, and a mismatch is a bug in the implementation.

## License

MIT ([LICENSE](LICENSE)): the generated files can be included in firmware under any license. Keep the copyright notice.
