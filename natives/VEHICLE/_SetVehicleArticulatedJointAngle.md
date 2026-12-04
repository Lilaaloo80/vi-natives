---
ns: VEHICLE
aliases: ["_SET_VEHICLE_ARTICULATED_JOINT_TARGET"]
confidence: rage.tools iter2-medium
---
## _SET_VEHICLE_ARTICULATED_JOINT_ANGLE

```c
// 0xE385B1084ABE6B63
void _SET_VEHICLE_ARTICULATED_JOINT_ANGLE(Vehicle p0, int p1, float p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04A91DE0",
 "calls": 16,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "axis<3: every articulated part (type 3) axis entry +0x38 = float, the field _SET_VEHICLE_DIGGER_ARM_POSITION writes for axis 1; scripts set axes 2,1,0 after _USE_TARGET then freeze. Sorts after _ANGLE_SPEED."
}
```
