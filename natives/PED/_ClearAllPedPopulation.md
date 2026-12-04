---
ns: PED
aliases: ["CHAL_MISSION_ADD_GOAL_PROGRESS_INT"]
confidence: rage.tools r1-medium
---
## _CLEAR_ALL_PED_POPULATION

```c
// 0x61911F28A157AEF7
void _CLEAR_ALL_PED_POPULATION(BOOL p0, BOOL p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04BC7700",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Demoted: loops the whole ped pool deleting peds, mission peds (+0xED bit0) only if b1; b0 also sweeps a second pool; no stats code. Used in a world reset beside CLEAR_AREA(300). Fits CLEAN_PED_WEAPON<x<CLEAR_ALL_PED_STATES; CHAL_MISSION breaks it."
}
```
