---
ns: TASK
aliases: ["_UPDATE_PED_TASK_TARGET_PARAMS"]
confidence: rage.tools iter2-medium
---
## _UPDATE_PED_TASK_TRAVEL_SPEED

```c
// 0x8852786E0E699005
void _UPDATE_PED_TASK_TRAVEL_SPEED(Ped p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044CBD10",
 "calls": 23,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Copies a script speed struct {f_8 float, f_C type>0, f_10} through the converter _TASK_LEAD_PED_WITH_SPEED/_TASK_WANDER_WITH_SPEED use and applies it to the active task via the SET_PED_DESIRED_MOVE_BLEND_RATIO helper. > _UPDATE_PED_TASK_TARGET_ENTITY."
}
```
