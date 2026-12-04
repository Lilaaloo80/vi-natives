---
ns: VEHICLE
aliases: ["_FREEZE_VEHICLE_ON_COLLISION_LOAD", "_FORCE_VEHICLE_WAIT_FOR_COLLISION"]
confidence: rage.tools estimate low
---
## _FORCE_VEHICLE_STAY_ACTIVE

```c
// 0x9057E2A16DD88D98
void _FORCE_VEHICLE_STAY_ACTIVE(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A81960",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: atomic set/clear bit 14 of +0x10 of vehicle comp 144da0df0; race setup beside SET_DISABLE_SUPERDUMMY, SET_ENTITY_LOAD_COLLISION_FLAG. Renamed from WAIT_FOR_COLLISION, which sorted after _FORCE_VEHICLE_THEFT_BY_PED."
}
```
