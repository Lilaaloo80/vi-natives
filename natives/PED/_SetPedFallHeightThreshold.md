---
ns: PED
aliases: ["SET_PED_EMISSIVE_SCALE", "_SET_PED_ENGAGEMENT_RANGE"]
confidence: rage.tools iter2-high
---
## _SET_PED_FALL_HEIGHT_THRESHOLD

```c
// 0x904A2993EA9F3327
void _SET_PED_FALL_HEIGHT_THRESHOLD(Ped p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BD8CD0",
 "calls": 18,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Stores -1..50 at +0xcb0 of ped comp 0x33, the field _GET_PED_FALL_HEIGHT_THRESHOLD reads as min(default,+0xcb0). Scripts pass 5/15/50, -1 to reset; bridgejumpers' 165 is rejected. Window DRUNKNESS..FLEE_ATTRIBUTES."
}
```
