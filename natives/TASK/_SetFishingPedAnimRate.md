---
ns: TASK
aliases: ["_SET_FISHING_ANIM_RATE"]
confidence: rage.tools iter1-medium
---
## _SET_FISHING_PED_ANIM_RATE

```c
// 0x8CFC4B146284F076
BOOL _SET_FISHING_PED_ANIM_RATE(Ped p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04A8F4E0",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "0x04A8F4E0 (3/1): resolves Ped, finds task 0x1BB (same fishing task as _GET_FISHING_REEL_INPUT) via 0x144eb7510, writes float to task+0x810, returns BOOL. story000 passes 1.0f/rate in fishing states 5/6 before _SET_FISHING_ROD_STATE_FLAGS; fits SET_ENABLE..SET_FORCE."
}
```
