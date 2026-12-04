---
ns: TASK
confidence: rage.tools iter1-high
---
## _TASK_SHARK_ATTACK_PED

```c
// 0x590A808DDABEEE4A
void _TASK_SHARK_ATTACK_PED(Ped p0, Ped p1, BOOL p2, float p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x044C81F0",
 "calls": 4,
 "arg_cells": 6,
 "return_cells": 0,
 "evidence": "0x044C81F0->0x044de860: ScriptTaskTypes[0xae] (0x5FA1DD74=SCRIPT_TASK_SHARK_ATTACK); sends shark ped at resolved targetPed (boatdisaster.cs, drugplaneaftermath.cs) with bool+float; sits directly before TASK_SHARK_CIRCLE_COORD."
}
```
