---
ns: TASK
aliases: ["TASK_PLANT_BOMB"]
confidence: rage.tools iter1-medium
---
## _TASK_PLAY_EVASIVE_ANIM_FROM_COORD

```c
// 0x77F8B2C300962D33
void _TASK_PLAY_EVASIVE_ANIM_FROM_COORD(Ped p0, Vector3 p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x044C7AD0",
 "calls": 1,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "0x044C7AD0->0x044e0830: ScriptTaskTypes[0x32] SCRIPT_TASK_EVASIVE_ANIM via SharedBy2_TaskEvasiveAnim with threat Vector3 (+0x160) & flag mask 0x1fffff; sits directly before TASK_EVASIVE_ANIM (C++ CommandTaskPlayEvasiveAnim); motelambulance.cs dive from coord."
}
```
