---
ns: PED
confidence: rage.tools estimate low
---
## _SET_SPORTS_PED_CONTROL_SCALE

```c
// 0x9E756C70052AED9B
void _SET_SPORTS_PED_CONTROL_SCALE(Ped p0, BOOL p1, float p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04A91330",
 "calls": 6,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "LOW: sports ped comp (created like _SET_SPORTS_PED_FLAG when enabling) +0x10 bit 20 = bool, notify 0x14, +0xcb4 = float when enabling; sports program calls (player,1,v) after _SET_SPORTS_PED_ENABLED and (ped,0,-1.0) on cleanup."
}
```
