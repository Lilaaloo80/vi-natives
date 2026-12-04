---
ns: TASK
aliases: ["_FOLLOW_AND_CONVERSE_ADD_AVOID_AREAS"]
confidence: rage.tools estimate low
---
## _ENABLE_PED_CONVERSE_BLOCKED_AREAS

```c
// 0x6BE8C71E50E68923
void _ENABLE_PED_CONVERSE_BLOCKED_AREAS(Ped p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044BE1D0",
 "calls": 10,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: ped task 0xDD, appends nonzero _TAG_GET_AREA ids to list +0x4a8; pairs with EDAA BLOCKED_VOLUMES (+0x478); sorts after AE52 ALLOWED_VOLUMES, before EVALUATE_PED_CARRIABLE_STRUGGLE_AVAILABLE. Allowed/blocked split a guess."
}
```
