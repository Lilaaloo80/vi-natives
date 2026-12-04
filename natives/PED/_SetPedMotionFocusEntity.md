---
ns: PED
aliases: ["_SET_PED_OBJECT_OF_INTEREST"]
confidence: rage.tools estimate low
---
## _SET_PED_MOTION_FOCUS_ENTITY

```c
// 0xB666544A553F11C4
void _SET_PED_MOTION_FOCUS_ENTITY(Ped p0, Entity p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BDA1C0",
 "calls": 17,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "LOW: (ped,entity): ped motion/intelligence comp target struct +0x1f90: handle +0x1fb8 = entity, null resets mode 5. Player + scene item/ped, beside TASK_CLEAR_LOOK_AT/SET_PLAYER_FORCED_ZOOM. Window SET_PED_MONEY..PATH_CLIMB"
}
```
