---
ns: VEHICLE
confidence: rage.tools estimate low
---
## _SET_MAX_HELI_WEAPON_BURST

```c
// 0x1B34698A7F7E8794
void _SET_MAX_HELI_WEAPON_BURST(Vehicle p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A90550",
 "calls": 24,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: heli only (+0xfa==1), flight-control component +0x22c = int; scripts pass 0/5/10/15/20 beside _SET_HELI_AVOIDANCE_ENABLED, TASK_HELI_MISSION, TASK_VEHICLE_AIM_AT_PED. Quantity unproven; window SetMaxGamePower<x<SetMinFuel."
}
```
