---
ns: TASK
aliases: ["TASK_PLANE_TAXI"]
confidence: rage.tools iter1-high
---
## _TASK_PLANE_TAKE_OFF

```c
// 0xBF6EE7295731A94A
void _TASK_PLANE_TAKE_OFF(Ped p0, Vehicle p1, Vector3 p2, Vector3 p3, float p4);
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
 "rva": "0x044C7A40",
 "calls": 8,
 "arg_cells": 9,
 "return_cells": 0,
 "evidence": "0x044C7A40->0x044e09d0: passes task 0x94 to SharedBy31_TaskBoatMission; ScriptTaskTypes[0x94]=0xEEC5697F=SCRIPT_TASK_PLANE_TAKE_OFF (distinct from 0x95=SCRIPT_TASK_PLANE_TAXI); takes runwayStart+runwayEnd Vector3s+0.2f (planesmuggling.cs)."
}
```
