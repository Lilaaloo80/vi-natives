---
ns: TASK
aliases: ["_REQUEST_TASK_COMPLETION_FOR_VEHICLE", "_REQUEST_ABORT_VEHICLE_TASK"]
confidence: rage.tools estimate low
---
## _REQUEST_DRIVE_TASK_REPLAN

```c
// 0xBC9EDC58F7E8F587
void _REQUEST_DRIVE_TASK_REPLAN(Vehicle p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04A8D570",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: vehicle drive task 0x1DD (shared with _SET_DRIVE_TASK_TARGET_COORD, which sets +0x320 bit0) sets +0x320 bit 0x100 once; story000 calls it when a 7s/20s timer expires. Effect of the bit unknown. > _REQUEST_BOAT_MOTION_RESET."
}
```
