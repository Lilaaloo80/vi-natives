---
ns: TASK
confidence: rage.tools iter1-high
---
## _TASK_GO_TO_ENTITY_AND_AIM_AT_HATED_ENTITIES_NEAR_COORD

```c
// 0x2532048ECA2A8720
void _TASK_GO_TO_ENTITY_AND_AIM_AT_HATED_ENTITIES_NEAR_COORD(Ped p0, Entity p1, Vector3 p2, float p3, float p4, int p5, int p6, Hash p7);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:
* **p5**:
* **p6**:
* **p7**:

## Research
```json
{
 "rva": "0x044C6160",
 "calls": 4,
 "arg_cells": 11,
 "return_cells": 0,
 "evidence": "0x044C6160->0x044e6290: builds goto-entity-and-aim task via SharedBy6_TaskGoToCoordWhileAimingAtCoord and dispatches ScriptTaskTypes[0x58]=0x5D5637FC=joaat(\"SCRIPT_TASK_GO_TO_ENTITY_AND_AIM_AT_HATED_ENTITIES_NEAR_COORD\"); fits 1-span window."
}
```
