---
ns: VEHICLE
aliases: ["GET_ENTRY_POINT_POSITION"]
confidence: rage.tools exe-ghidra-medium
---
## _GET_ENTRY_POINT_POSITION

```c
// 0xBB2C8FCDBC316DF1
Vector3 _GET_ENTRY_POINT_POSITION(Ped p0, Vehicle p1, int seat);
```

## Parameters
* **p0**:
* **p1**:
* **seat**:

## Return value

## Research
```json
{
 "rva": "0x04BF41B0",
 "calls": 11,
 "arg_cells": 5,
 "return_cells": 2,
 "evidence": "seat+1 -> entry point index (shared with IS_ENTRY_POINT_FOR_SEAT_CLEAR) -> entry point -> position for the ped (1416a25d0) returned as a 2-cell vector; scripts feed it to TASK_FOLLOW_NAV_MESH_TO_COORD before TASK_ENTER_VEHICLE"
}
```
