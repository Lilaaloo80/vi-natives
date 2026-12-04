---
ns: TASK
aliases: ["_SUB_TASK_PED_IN_SCRIPT_AREA"]
confidence: rage.tools iter1-medium
---
## _STROLL_IN_AREA

```c
// 0x9610BF2F2B098A0D
void _STROLL_IN_AREA(Ped p0, int p1, Ped p2, int p3, Hash p4);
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
 "rva": "0x04464F50",
 "calls": 31,
 "arg_cells": 7,
 "return_cells": 0,
 "evidence": "0x04464F50->0x0447bc20 resolves script area (0x144f1f810), builds task 0x143a5daa0 (vtable 0x146524da0), dispatches ScriptTaskTypes 29 (0x1d, _0x7A81BE37) via 0x141a5f680. Used in motelmontage/robberbankjob/bankheistfinale with _TAG_GET_AREA and GET_SCRIPT_TASK_STATUS(ped,29)."
}
```
