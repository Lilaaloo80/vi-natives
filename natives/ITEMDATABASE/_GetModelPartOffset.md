---
ns: ITEMDATABASE
aliases: ["_GET_MODEL_PART_INFO"]
confidence: rage.tools estimate low
---
## _GET_MODEL_PART_OFFSET

```c
// 0xC2CD1FDE5F355294
Any _GET_MODEL_PART_OFFSET(Any p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value
Returns 3 cells.

## Research
```json
{
 "rva": "0x04A846C0",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 3,
 "evidence": "LOW: (model key, index 0/1) -> sorted 0x70-stride table 14763b978; returns the vector at entry +0x38 (index 0) or +0x4c (else), 3 cells; shared reads [0] of both for _GET_VEHICLE_MODEL_FROM_ITEM. Noun guessed."
}
```
