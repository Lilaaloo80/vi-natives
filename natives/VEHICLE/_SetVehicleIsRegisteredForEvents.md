---
ns: VEHICLE
aliases: ["_SET_VEHICLE_IS_PLAYER_ALLY"]
confidence: rage.tools estimate low
---
## _SET_VEHICLE_IS_REGISTERED_FOR_EVENTS

```c
// 0xF8AF6C4B3908C2AD
void _SET_VEHICLE_IS_REGISTERED_FOR_EVENTS(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03CD8B40",
 "calls": 10,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: sets bit 10 of +0x10 of the vehicle's +0x9c record; set with _SET_PED_REGISTERED_FOR_EVENTS(ped,1) on a ped and its vehicle, both cleared together in a release loop. Window CAM_OVERRIDE..POPULATION_BUDGET."
}
```
