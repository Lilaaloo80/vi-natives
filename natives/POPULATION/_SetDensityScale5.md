---
ns: POPULATION
aliases: ["_SET_DENSITY_MULTIPLIER_FOR_CATEGORY_0"]
confidence: rage.tools estimate low
---
## _SET_DENSITY_SCALE_5

```c
// 0x68EF9B06B8871B09
void _SET_DENSITY_SCALE_5(float p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BD6540",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: 0x143b6e4c0(0, f) clamps 0..1 into ped population category scale array 0x149274020 slot 0; worldevents flag 0x100. Category meaning unknown; suffix is rva order, not slot."
}
```
