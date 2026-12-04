---
ns: TASK
aliases: ["_GET_SCRIPT_TASK_ACTION_TIME"]
confidence: rage.tools iter1-high
---
## _TIME_IN_SCRIPT_TASK

```c
// 0xDA0746BD58EF23A2
float _TIME_IN_SCRIPT_TASK(Ped p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x044CC150",
 "calls": 6,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "0x044CC150->FUN_1444d1800 remaps task via SharedBy8_GetScriptTaskStatus, finds active task via FUN_141f7d210, returns *(float*)(*(entry+0x18)+0xd8) or -1.0f; exact match to RDR3 community _GET_SCRIPT_TASK_ACTION_TIME (C++ Get* drops Command); renamed to fit LIS window. [RDR2 same native: _GET_SCRIPT_TASK_ACTION_TIME] ["
}
```
