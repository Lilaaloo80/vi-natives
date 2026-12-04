---
ns: VEHICLE
aliases: ["_GET_NAVIGATION_LIMIT_AT_VEHICLE", "_GET_VEHICLE_ROAD_SPEED_LIMIT"]
confidence: rage.tools estimate low
---
## _GET_NAVIGATION_MAX_DISTANCE_FOR_VEHICLE

```c
// 0x46E82A5954F3ADAE
float _GET_NAVIGATION_MAX_DISTANCE_FOR_VEHICLE(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A84AB0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: -1.0 if no vehicle; else float +0xc of global component 0x4f when present, else 700.0 or 2450.0 by a flag of the vehicle's occupant. Distance-like, not a speed limit. Local order forces GetNameHashOfGuid<x<GetNavigationPosition."
}
```
