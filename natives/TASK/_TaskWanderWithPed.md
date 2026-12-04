---
ns: TASK
confidence: rage.tools iter1-high
---
## _TASK_WANDER_WITH_PED

```c
// 0x315D07B534D88A3C
void _TASK_WANDER_WITH_PED(Ped p0, Ped p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044CA8A0",
 "calls": 1,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "0x044CA8A0->SharedBy2_TaskWanderWithPed->SharedBy4_TaskWanderWithPed (shared with TASK_WANDER_AND_CONVERSE_WITH_PED) with fixed defaults and ScriptTaskTypes[0x3c]=SCRIPT_TASK_FOLLOW_AND_CONVERSE_WITH_PED; NOT TASK_WHISTLE_ANIM; targetpracticefriendlyfire.cs passes two peds."
}
```
