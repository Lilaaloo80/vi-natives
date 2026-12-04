---
ns: VEHICLE
aliases: ["_ARE_ALL_PLANE_ELEVATORS_INTACT", "_ARE_ALL_VEHICLE_DOORS_INTACT"]
confidence: rage.tools r1-high
---
## _ARE_ALL_ELEVATORS_BROKEN

```c
// 0x1D91856CFCC36D71
BOOL _ARE_ALL_ELEVATORS_BROKEN(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A7EA10",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Plane only: true when every part of group +0x20 is detached (same 140a57bc0 test), the group _IS_ANY_ELEVATOR_BROKEN tests with ANY. Was DOORS_INTACT; sorts after _ARE_ALL_AILERONS_BROKEN and before _ARE_ALL_VEHICLE_PARTS_*."
}
```
