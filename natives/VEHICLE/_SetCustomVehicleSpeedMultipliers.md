---
ns: VEHICLE
confidence: rage.tools exe-ghidra-medium
---
## _SET_CUSTOM_VEHICLE_SPEED_MULTIPLIERS

```c
// 0x1B9C1D158B720C17
void _SET_CUSTOM_VEHICLE_SPEED_MULTIPLIERS(Vehicle p0, float multiplier1, float multiplier2, float multiplier3);
```

## Parameters
* **p0**:
* **multiplier1**:
* **multiplier2**:
* **multiplier3**:

## Research
```json
{
 "rva": "0x04A8ED60",
 "calls": 5,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "(vehicle,f,f,f): vehicle driving AI (TASK_HELI_CHASE-shared) +0xcd0/+0xcd4/+0xcd8 = floats, +0x3078 |= 2 (override on); scripts reset with (1,1,1) beside SET_DRIVER_ABILITY/RACING_MODIFIER and waypoint playback speed overrides."
}
```
