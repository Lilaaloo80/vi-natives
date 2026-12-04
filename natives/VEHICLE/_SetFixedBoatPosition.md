---
ns: VEHICLE
aliases: ["_SET_FIXED_WATER_POSITION", "_SET_FLOATING_IN_PLACE"]
confidence: rage.tools iter2-medium
---
## _SET_FIXED_BOAT_POSITION

```c
// 0xEE1A7C2D94AC0B47
void _SET_FIXED_BOAT_POSITION(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A8F670",
 "calls": 30,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "(vehicle, BOOL): boats/amphibians only (SET_BOAT_ANCHOR helpers); on enable resets the buoyancy helper for types 9..11 and snapshots position/orientation to hold it; scripts set 1 while an anim scene pauses. Must sort between _FISHING_ROD and _FLASHLIGHT."
}
```
