---
ns: PED
aliases: ["_GET_PED_TASK_TARGET_ENTITY", "_GET_PED_TARGET_FROM_COMBAT_PED"]
confidence: rage.tools iter1-medium
---
## _GET_PED_RIDING_VEHICLE

```c
// 0xBE6D5ABED21E81D5
Entity _GET_PED_RIDING_VEHICLE(Ped p0, BOOL includeInactive);
```

## Parameters
* **p0**:
* **includeInactive**:

## Return value

## Research
```json
{
 "rva": "0x044BF380",
 "calls": 18,
 "arg_cells": 3,
 "return_cells": 2,
 "evidence": "0x044BF380->0x044f56f0: NOT GET_PED_TARGET_FROM_COMBAT_PED; checks task 0x10A +0x128 or comp 144da6540 (143ccaa30 gated by p1||+0x3164==1); scripts call on PLAYER_PED_ID with _IS_PED_RIDING_ON_VEHICLE (10x) & compare to Vehicle (brokendowncarshady/motelsalton)."
}
```
