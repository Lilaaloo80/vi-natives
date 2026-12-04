---
ns: PED
aliases: ["_SET_PED_RELATIONSHIP_TARGET", "_SET_PED_SCRIPTED_BEHAVIOUR_PROFILE"]
confidence: rage.tools iter2-medium
---
## _SET_PED_PRIORITY_TARGET

```c
// 0x55B556B1A49A69CE
void _SET_PED_PRIORITY_TARGET(Ped p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03CD8450",
 "calls": 59,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "int +0x1058 of combat comp 0x2000f. Values: player/jason/lucia/rel_player_ally; set before TASK_COMBAT_HATED_TARGETS, reset to 0 by an 8 s script timer. Twin of 0x27BE (+0x1040). Window OWNS_ANIMAL..SHOOT_RATE, after 0x6FFA."
}
```
