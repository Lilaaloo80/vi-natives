---
ns: TASK
confidence: rage.tools iter1-high
---
## _TASK_SHARK_CIRCLE_PED

```c
// 0x42DF04CF8F2D2B40
void _TASK_SHARK_CIRCLE_PED(Ped p0, Ped p1, float p2, float p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x044C8300",
 "calls": 2,
 "arg_cells": 6,
 "return_cells": 0,
 "evidence": "0x044C8300->0x044de580: ScriptTaskTypes[0xad] SCRIPT_TASK_SHARK_CIRCLE_PED; shares circle task ctors with TASK_SHARK_CIRCLE_COORD (0xac), targeting resolved targetPed with moveBlendRatio+radius (boatdisaster.cs, treasurehuntercharter.cs)."
}
```
