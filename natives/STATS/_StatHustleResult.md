---
ns: STATS
confidence: rage.tools iter1-medium
---
## _STAT_HUSTLE_RESULT

```c
// 0x3AC50C3C66808414
void _STAT_HUSTLE_RESULT(int p0, int p1, Any p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04463C70",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04463C70->0x0447ca80->0x143334f00 posts (int,int,int64) stats event (ctor 0x14332c050) to pool 0x148568a78. Single caller gamemodes.story000:272529 passes (p1.f_80, p1.f_50, 0) then logs cloud time; sorts between _STAT_HUNTER_PED_SOLD and STAT_ID_GET_BOOL."
}
```
