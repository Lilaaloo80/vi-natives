---
ns: STATS
aliases: ["_STAT_HOBBY_BEGIN"]
confidence: rage.tools estimate low
---
## _STAT_GYM_ENTERED

```c
// 0x85681B14BD101642
void _STAT_GYM_ENTERED(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04463A00",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: posts stats message 0xcb with a gym hash (func_2562CA location map, grandmajestic...) when a gym session starts, next to ACTIVATE_GOAL_CONTEXT; twin _STAT_GYM_EXITED (0xcc). Exercises are benchpress/treadmill/pullup/dips/bike"
}
```
