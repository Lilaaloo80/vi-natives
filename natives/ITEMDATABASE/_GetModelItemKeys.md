---
ns: ITEMDATABASE
confidence: rage.tools estimate low
---
## _GET_MODEL_ITEM_KEYS

```c
// 0x4FB74118B6329EAD
void _GET_MODEL_ITEM_KEYS(Any p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A84620",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: vehicle model table 14a922f30 (as _GET_ALL_VEHICLE_MODEL_TAGS) by 64-bit key; walks record +0x48 groups and pushes every child item key +0x20 into a script array. Kind 1 of the pair with _GET_MODEL_ITEMS in shared."
}
```
