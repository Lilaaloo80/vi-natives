---
ns: VEHICLE
aliases: ["_SET_LIGHT_TARGET_PED"]
confidence: rage.tools estimate low
---
## _SET_LIABLE_PED_FOR_VEHICLE_ALARM

```c
// 0x5FC35E2C773B430B
void _SET_LIABLE_PED_FOR_VEHICLE_ALARM(Vehicle p0, Ped p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A902A0",
 "calls": 2,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "LOW: vehicle alarm/audio component (helper shared with START_VEHICLE_ALARM, _SET_VEHICLE_ALARM_TIME) +0x138 = registered ped ref (0 clears); both callers pass a tagged ped right after START_VEHICLE_ALARM. Ped's role guessed."
}
```
