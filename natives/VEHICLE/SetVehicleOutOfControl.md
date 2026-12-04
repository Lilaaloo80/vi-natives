---
ns: VEHICLE
confidence: rage.tools exe-ghidra-official
---
## SET_VEHICLE_OUT_OF_CONTROL

```c
// 0x6F3C6EA75E7D4D13
void SET_VEHICLE_OUT_OF_CONTROL(Vehicle p0, BOOL killDriver, BOOL explodeOnImpact, Ped culprit);
```

## Parameters
* **p0**:
* **killDriver**:
* **explodeOnImpact**:
* **culprit**:

## Research
```json
{
 "rva": "0x04A94090",
 "calls": 8,
 "arg_cells": 6,
 "return_cells": 0,
 "evidence": "First bool kills the driver (culprit ped as source), then the vehicle's out-of-control vfunc; second bool sets an explode-on-impact flag (bit 14); callers then zero engine health; official name sole one in window"
}
```
