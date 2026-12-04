---
ns: TASK
aliases: ["_TASK_WANDER_WITH_STYLE", "_TASK_WANDER_WITH_SETTINGS"]
confidence: rage.tools iter1-high
---
## _TASK_WANDER_WITH_SPEED

```c
// 0x4ADD532BD741B248
void _TASK_WANDER_WITH_SPEED(Ped p0, Any* p1, float p2, int p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x044CA920",
 "calls": 23,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "0x044CA920->FUN_1444d48b0 decodes speed struct {0.5f,1,1} via SharedBy8_TaskFollowNavMeshToCoord, builds CTaskWander with flags 1/2/4/8, dispatches ScriptTaskTypes[0xfd]=0x5125E835=SCRIPT_TASK_WANDER_WITH_SPEED (exact JOAAT); fits (WANDER_SWIM..TEXT_BLOCK_DELETE)."
}
```
