---
ns: VEHICLE
aliases: ["_IS_ANY_VEHICLE_PART_BROKEN", "_IS_ANY_PLANE_RUDDER_BROKEN"]
confidence: rage.tools iter2-medium
---
## _IS_ANY_WING_BROKEN

```c
// 0x7B709051A1569264
BOOL _IS_ANY_WING_BROKEN(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A888E0",
 "calls": 11,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Plane-only (+0xfa==1) any-broken sweep over part group +0x70/+0x78, the group _ARE_ALL_VEHICLE_WINGS_INTACT reads (aileron +0x10, elevator +0x20, propeller +0x30, rudder +0x60). Scripts fail a plane on it. IsAnyRudderBroken < W < IsBig."
}
```
