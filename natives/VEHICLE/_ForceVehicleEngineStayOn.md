---
ns: VEHICLE
aliases: ["_FORCE_VEHICLE_ENGINE_OFF"]
confidence: rage.tools estimate low
---
## _FORCE_VEHICLE_ENGINE_STAY_ON

```c
// 0x480A9699F266E31D
void _FORCE_VEHICLE_ENGINE_STAY_ON(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A818A0",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: driver-AI component 0x30011 (getter shared with _SET_VEHICLE_ROAD_LINK_FORCED): override bit 8 of +0x3078, +0x1e5e = toggle. Boat script calls it after SET_VEHICLE_ENGINE_ON and SET_BOAT_ANCHOR(0), and after a waypoint task. Effect inferred."
}
```
