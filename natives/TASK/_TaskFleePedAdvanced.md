---
ns: TASK
aliases: ["TASK_FLEE_FROM_PED", "_TASK_FLEE_FROM_PED"]
confidence: rage.tools iter1-medium
---
## _TASK_FLEE_PED_ADVANCED

```c
// 0xEEA36FAE7FABEB0A
void _TASK_FLEE_PED_ADVANCED(Entity p0, Entity fleeTarget, int fleeStyle, Any flags, float p4, int p5, Entity p6);
```

## Parameters
* **p0**:
* **fleeTarget**:
* **fleeStyle**:
* **flags**:
* **p4**:
* **p5**:
* **p6**:

## Research
```json
{
 "rva": "0x044C5080",
 "calls": 650,
 "arg_cells": 10,
 "return_cells": 0,
 "evidence": "0x044C5080->0x044e9250: builds ScriptTaskTypes[0x37] (SCRIPT_TASK_FLEE) via SharedBy8_TaskFleePed with safeDistance/fleeTime/preferredVehicle; 10/0 exact ped twin of _TASK_FLEE_COORD_ADVANCED before _TASK_FLEE_PED_VIA_ADVANCED; NOT RDR3 _TASK_FLEE_FROM_PED."
}
```
