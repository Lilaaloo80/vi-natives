---
ns: PED
aliases: ["_REQUEST_BEHAVIOUR_FLAG_ON_PED"]
confidence: rage.tools estimate low
---
## _REQUEST_AMBIENT_LOOK_AT_FOR_PED

```c
// 0x568CC7DB2DA2B00B
void _REQUEST_AMBIENT_LOOK_AT_FOR_PED(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044C2220",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: true sets bit 5 of ped comp 0x25 +0x1550 and clears it in +0x1558, the block mask _ENABLE_PED_AMBIENT_LOOK_AT toggles; false only clears +0x1550. Sorts _REMOVE_TASK_CARRIABLE < x < _REQUEST_AUTOPILOT_DRIVE_FLAG."
}
```
