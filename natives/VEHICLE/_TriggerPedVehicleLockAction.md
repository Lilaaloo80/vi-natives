---
ns: VEHICLE
confidence: rage.tools estimate low
---
## _TRIGGER_PED_VEHICLE_LOCK_ACTION

```c
// 0x45CA593B91381B6F
void _TRIGGER_PED_VEHICLE_LOCK_ACTION(Vehicle p0, Ped p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04A96400",
 "calls": 6,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "LOW: arg0 resolved as vehicle, arg1 as ped; builds item-interaction event 0x15 for the ped about the vehicle, sets flag 0x20000000 (bool) or 0x8000; scripts follow with SET_VEHICLE_DOORS_LOCKED, alternative to _SET_VEHICLE_NEEDS_KEYS."
}
```
