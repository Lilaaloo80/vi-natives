---
ns: VEHICLE
aliases: ["GET_VEHICLE_ACCELERATION", "_GET_VEHICLE_AXIS_EXTENT", "_GET_VEHICLE_BASE_ARM_POSITION"]
confidence: rage.tools estimate low
---
## _GET_VEHICLE_AXIS_POSITION

```c
// 0xD4D958DC886674C1
float _GET_VEHICLE_AXIS_POSITION(Vehicle p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04A860E0",
 "calls": 10,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: axis<3, first articulated part (type 3, digger-arm gadget) joint entry +0x34 float, else FLT_MAX; scripts cache axis values to detect change. Window After AttachedToCargobob..BodyHealth rules out an ARTICULATED_JOINT noun."
}
```
