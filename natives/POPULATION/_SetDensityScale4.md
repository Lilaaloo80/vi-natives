---
ns: POPULATION
aliases: ["_SET_DENSITY_MULTIPLIER_FOR_CATEGORY_3"]
confidence: rage.tools estimate low
---
## _SET_DENSITY_SCALE_4

```c
// 0x2FA6155207FE6D2E
void _SET_DENSITY_SCALE_4(float p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BD64F0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: 0x143b6e4c0(3, f) clamps 0..1 into ped population category scale array 0x149274020 slot 3; worldevents flag 0x800 sets it with slots 4 and 5. Category meaning unknown; suffix is rva order, not slot."
}
```
