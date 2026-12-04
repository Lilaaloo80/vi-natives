---
ns: POPULATION
aliases: ["_SET_DENSITY_MULTIPLIER_FOR_CATEGORY_2"]
confidence: rage.tools estimate low
---
## _SET_DENSITY_SCALE_6

```c
// 0x99493085D9FE3483
void _SET_DENSITY_SCALE_6(float p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BD6590",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: 0x143b6e4c0(2, f) clamps 0..1 into ped population category scale array 0x149274020 slot 2; worldevents flag 0x200. No setter for slot 1 exists. Category meaning unknown; suffix is rva order, not slot."
}
```
