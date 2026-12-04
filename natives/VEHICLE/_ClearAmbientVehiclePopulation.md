---
ns: VEHICLE
aliases: ["_CLEAR_AMBIENT_POPULATION"]
confidence: rage.tools iter1-medium
---
## _CLEAR_AMBIENT_VEHICLE_POPULATION

```c
// 0xDDC1721536129101
void _CLEAR_AMBIENT_VEHICLE_POPULATION();
```

## Research
```json
{
 "rva": "0x03CCE090",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "0x03CCE090->143cea980 sets one-shot byte 0x1492dfac0=1. Only call in worldevents.cs:3276 runs right when VEHICLE::SET_AMBIENT_VEHICLE_RANGE_MULTIPLIER_THIS_FRAME hits <=0.0f. Sorts before _CLEAR_CAM_DOF_PARAMS in CHAL_IS_GOAL_ACTIVE..COLLECTABLE_GET_SUBCATEGORY."
}
```
