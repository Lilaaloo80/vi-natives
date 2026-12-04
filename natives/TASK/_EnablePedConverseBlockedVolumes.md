---
ns: TASK
aliases: ["_ENABLE_PED_TASK_VOLUMES"]
confidence: rage.tools estimate low
---
## _ENABLE_PED_CONVERSE_BLOCKED_VOLUMES

```c
// 0xEDAA64445FAD9F75
void _ENABLE_PED_CONVERSE_BLOCKED_VOLUMES(Ped p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044BE230",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: converse task 0xDD list +0x478 (volumes), twin of 6BE8 BLOCKED_AREAS (+0x4a8) as AE52 (+0x488) is of 7615 (+0x4b8). Scripts pass volumes right before TASK_FOLLOW_AND_CONVERSE_WITH_PED. Allowed/blocked split is a guess."
}
```
