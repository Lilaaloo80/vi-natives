---
ns: POPULATION
aliases: ["_SET_DENSITY_MULTIPLIER_FOR_CATEGORY_5"]
confidence: rage.tools estimate low
---
## _SET_DENSITY_SCALE_1

```c
// 0xF9FD66AF8509B6C3
void _SET_DENSITY_SCALE_1(float p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BD6400",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: 0x143b6e4c0(5, f) clamps 0..1 into the 7-slot ped population category scale array 0x149274020 slot 5; scale<=0 blocks the category, scales its max count. worldevents flag 0x800 with slots 3,4. Suffix is rva order, not slot."
}
```
