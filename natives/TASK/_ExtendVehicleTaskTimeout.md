---
ns: TASK
aliases: ["_FORCE_HELI_TASK_TIMEOUT"]
confidence: rage.tools iter2-medium
---
## _EXTEND_VEHICLE_TASK_TIMEOUT

```c
// 0x424322D68CD4480D
BOOL _EXTEND_VEHICLE_TASK_TIMEOUT(Vehicle p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x044BE2F0",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "finds vehicle intelligence task 0x1ce, sets flags 0xe0 at +0x2f0 and stores the int (script passes 20000) at +0x390; true when the task exists. Window EVALUATE_PED_CARRIABLE_STRUGGLE_AVAILABLE..GET_ACTIVE_VEHICLE_MISSION_TYPE"
}
```
