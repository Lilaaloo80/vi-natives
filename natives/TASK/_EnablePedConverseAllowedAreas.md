---
ns: TASK
aliases: ["_FOLLOW_AND_CONVERSE_ADD_AREAS"]
confidence: rage.tools estimate low
---
## _ENABLE_PED_CONVERSE_ALLOWED_AREAS

```c
// 0x7615D0A185F4B2AC
void _ENABLE_PED_CONVERSE_ALLOWED_AREAS(Ped p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044BE110",
 "calls": 24,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: ped task 0xDD, appends nonzero _TAG_GET_AREA ids to list +0x4b8; twin of AE52 ALLOWED_VOLUMES (+0x488) as 6BE8 (+0x4a8) is of EDAA (+0x478). Script task 60. Allowed/blocked split a guess, kept consistent with siblings."
}
```
