---
ns: VEHICLE
confidence: rage.tools estimate low
---
## _SET_HELI_CONTROL_SCALAR

```c
// 0xC4FFB93352332618
void _SET_HELI_CONTROL_SCALAR(Vehicle p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044C3210",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: demoted SET_FORKLIFT_FORK_HEIGHT: only stores the float at +0x228 of vehicle comp 0x13 (holds the direct-control bit); script sets 1.0 before TASK_HELI_MISSION. Fork code is 0xA44F. Sorts SetFlyingVehicleFaceTarget<x<SetHeliDesiredHeading."
}
```
