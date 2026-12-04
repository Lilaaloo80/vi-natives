---
ns: PED
aliases: ["_TASK_RESET_PED_SCENARIO_STATE"]
confidence: rage.tools estimate low
---
## _TERMINATE_PED_SCENARIO_PROPS

```c
// 0x1747ECB9021335F9
BOOL _TERMINATE_PED_SCENARIO_PROPS(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04468AB0",
 "calls": 5,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: unless the ped runs locked task 0x72 (comp 0x46 +0x650), walks comp 0x3d prop list (_GET_PED_REGISTER_PROP's) with the cleanup TERMINATE_THREAD shares; returns true. Called after scenario exit. Window > _TASK_SET_SCENARIO_POINT_FLAG."
}
```
