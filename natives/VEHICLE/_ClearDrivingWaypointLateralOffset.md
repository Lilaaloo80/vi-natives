---
ns: VEHICLE
aliases: ["_CLEAR_GUID_OBJECT_TARGET"]
confidence: rage.tools iter2-high
---
## _CLEAR_DRIVING_WAYPOINT_LATERAL_OFFSET

```c
// 0x07D64BA4BED55C55
void _CLEAR_DRIVING_WAYPOINT_LATERAL_OFFSET(Vehicle p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04A7FA20",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Same waypoint-task getter as _SET_DRIVING_WAYPOINT_LATERAL_OFFSET; zeroes its +0x550 offset and resets the route points' per-point offsets (+0x478, stride 0xa0). Clear twin of that setter; window CAN_USE_WEAPON_ON_PARACHUTE..CLEAR_LAST_DRIVEN_VEHICLE."
}
```
