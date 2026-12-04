---
ns: WEAPON
aliases: ["_GET_MODEL_WEAPON_COMPONENTS"]
confidence: rage.tools estimate low
---
## _GET_MODIFICATIONS_OF_WEAPON_ITEM

```c
// 0xEA6BBD45D8A1E164
BOOL _GET_MODIFICATIONS_OF_WEAPON_ITEM(int p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04A847F0",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: weapon table 14a922f88 (ammo/clip natives) record for the key, slot iterator 145220bc0 picks the default entry, its key list copied into the array; scripts foreach it after _ITEMDATABASE_DOES_ITEM_HAVE_TAG. Before _GET_MODIFIER_ITEM_KEYS."
}
```
