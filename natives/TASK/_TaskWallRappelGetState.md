---
ns: TASK
aliases: ["_GET_PED_SCRIPT_STATE", "_GET_TASK_STATE_FOR_PED"]
confidence: rage.tools iter1-high
---
## _TASK_WALL_RAPPEL_GET_STATE

```c
// 0x54F7DAE69D416CF8
int _TASK_WALL_RAPPEL_GET_STATE(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044CC1E0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "0x044CC1E0->FUN_1444d17b0 queries ped task tree +0x120 for task 0x3c via SharedBy39_TaskSkyDive, returning signed state byte or -1; _TASK_RAPPEL_DOWN_WALL ctor FUN_143a48d20 sets task type 0x3c; coastguardstealhelis.cs registers coa_helis_prompt_rappel then polls !=3."
}
```
