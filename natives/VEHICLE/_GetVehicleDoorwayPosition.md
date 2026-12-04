---
ns: VEHICLE
aliases: ["_GET_VEHICLE_DOOR_SIDE_POSITION"]
confidence: rage.tools estimate low
---
## _GET_VEHICLE_DOORWAY_POSITION

```c
// 0x81289C2011ED8A5D
Vector3 _GET_VEHICLE_DOORWAY_POSITION(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04A86550",
 "calls": 11,
 "arg_cells": 3,
 "return_cells": 2,
 "evidence": "LOW: CVehicle vfunc +0x450 writes a Vector3 for a bool side, zero without vehicle; scripts offset it and TASK_FOLLOW_NAV_MESH_TO_COORD peds there after exit. Window _GET_VEHICLE_DOORS_LOCKED_FOR_PED<x<GET_VEHICLE_ENGINE_HEALTH."
}
```
