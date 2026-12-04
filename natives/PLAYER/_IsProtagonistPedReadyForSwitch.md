---
ns: PLAYER
aliases: ["_IS_PLAYER_VIEWING_PED", "_IS_PLAYER_WITH_PED_INTERACTION_READY"]
confidence: rage.tools estimate low
---
## _IS_PROTAGONIST_PED_READY_FOR_SWITCH

```c
// 0x317FC19343F91A7B
BOOL _IS_PROTAGONIST_PED_READY_FOR_SWITCH(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04503560",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: true while the _CHANGE_PLAYER_TO_PED flag 0x14a9515a0 is set; else within 200 m of the local player checks both task states and that neither is in an item interaction. story000 tests a perschar ped in switch setup. Sorts <_IS_PROTAGONIST_REL.."
}
```
