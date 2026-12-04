---
ns: MISC
aliases: ["GET_OWNER_OF_SCRIPT_ENTITY"]
confidence: rage.tools estimate low
---
## _GET_OVERRIDE_ITEM_ID

```c
// 0x144D456E691F7AD6
Hash _GET_OVERRIDE_ITEM_ID(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C0BD90",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: binary-searches item table 0x14ab7f650 +0x370/+0x378 (shared with _GET_OBJECT_ITEM_HASH) and returns entry +0xb0 mapping, 0 when absent or equal to input; window OffsetFromEntityInWorldCoords..OwnedEntity."
}
```
