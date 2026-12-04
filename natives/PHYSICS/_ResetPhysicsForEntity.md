---
ns: PHYSICS
aliases: ["_RESET_PHYSICAL_TRANSFORM", "_RESET_ENTITY_PHYSICS"]
confidence: rage.tools iter1-medium
---
## _RESET_PHYSICS_FOR_ENTITY

```c
// 0x86172DA55B3ACE36
void _RESET_PHYSICS_FOR_ENTITY(Entity p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04505A70",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x04505A70->FUN_144512fa0: resolves physical entity (types 2..4), gets phInst +0x38 -> +0x20 and calls vfunc +0x68 unless flag 8 set; called after SET_ENTITY_COORDS/SNAP_OBJECT_JOINT_TO_RATIO and before FREEZE/ATTACH. Sorts between _RESET_PED_* and _RESET_PLAYER_*."
}
```
