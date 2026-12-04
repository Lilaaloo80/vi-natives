---
ns: VEHICLE
confidence: rage.tools iter2-medium
---
## _SET_VEHICLE_ARTICULATED_JOINT_USE_TARGET

```c
// 0x2EC822AA99C53D68
void _SET_VEHICLE_ARTICULATED_JOINT_USE_TARGET(Vehicle p0, int p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04A91F00",
 "calls": 14,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "axis<3: articulated part (type 3) axis entry byte +0x45 = bool; scripts set axes 2,1,0 to 1 before the per-axis _ANGLE values. After _LIMITS, before SET_VEHICLE_AUTOMATICALLY_ATTACHES."
}
```
