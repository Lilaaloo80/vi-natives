---
ns: VEHICLE
aliases: ["_SET_VEHICLE_SLOW_DOWN_FOR_COMBAT"]
confidence: rage.tools estimate low
---
## _SET_VEHICLE_SLOW_AT_CORNERS

```c
// 0x93B1AD06A957D264
void _SET_VEHICLE_SLOW_AT_CORNERS(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A946C0",
 "calls": 11,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: driver flags comp 0x30011 (144e24670) +0x14 bit 4, flag id 0x24 notify (same flag set as _SET_LAW_IGNORE_VEHICLE, _SET_VEHICLE_CAN_PULL_OVER); set 1 beside TASK_VEHICLE_FOLLOW_WAYPOINT_RECORDING. Noun guessed."
}
```
