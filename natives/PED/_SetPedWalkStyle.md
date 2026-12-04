---
ns: PED
aliases: ["_SET_PED_WALK_PACE"]
confidence: rage.tools iter2-high
---
## _SET_PED_WALK_STYLE

```c
// 0x8FF7D24E3A0C8899
void _SET_PED_WALK_STYLE(Ped p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BDAA60",
 "calls": 12,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Nav component +0x1610 = hash when non-zero; _CLEAR_PED_WALK_STYLE zeroes the same field. Scripts pass Hash slow/brisk/jogger. Sorts _SET_PED_VISUAL_WETNESS_RANGE < x < _SET_PED_WETNESS_AMOUNT."
}
```
