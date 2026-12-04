---
ns: TASK
aliases: ["_SUB_TASK_PED_TO_PED"]
confidence: rage.tools iter1-medium
---
## _STROLL_WITH_PED

```c
// 0x71AFD7922C6D05A4
void _STROLL_WITH_PED(Ped p0, Ped p1, int p2, Hash p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x04464FF0",
 "calls": 2,
 "arg_cells": 6,
 "return_cells": 0,
 "evidence": "0x04464FF0->0x0447bb30 builds the same task 0x143a5daa0 as 0x9610BF2F without a script area and dispatches ScriptTaskTypes 29 (0x1d, _0x7A81BE37) via 0x141a5f680. Called inside sequence in bankheistfinale:164518 right after 0x9610BF2F and in motelstealcontracts:24227."
}
```
