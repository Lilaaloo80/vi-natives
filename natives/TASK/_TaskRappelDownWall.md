---
ns: TASK
confidence: rage.tools iter1-high
---
## _TASK_RAPPEL_DOWN_WALL

```c
// 0x8F32D78F7BC2CA1D
void _TASK_RAPPEL_DOWN_WALL(Ped p0, Vector3 p1, Vector3 p2, float p3, Entity p4);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:

## Research
```json
{
 "rva": "0x044C7E20",
 "calls": 1,
 "arg_cells": 9,
 "return_cells": 0,
 "evidence": "0x044C7E20->0x044dfb60: ScriptTaskTypes[0xa0] SCRIPT_TASK_RAPPEL_DOWN_WALL; resolves 2-cell rope from PHYSICS::_ROPE_CREATE (coastguardstealhelis.cs) and allocates task 0x3c; sits directly before TASK_RAPPEL_FROM_HELI (no clipSet param)."
}
```
