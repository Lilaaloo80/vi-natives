---
ns: TASK
aliases: ["_GET_BOAT_DRIVE_TASK_STATE", "_GET_CAR_TASK_STATE"]
confidence: rage.tools iter2-medium
---
## _GET_CAR_AUTOPILOT_STATE

```c
// 0xC6FC12853E50A12C
int _GET_CAR_AUTOPILOT_STATE(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044BE5C0",
 "calls": 4,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Vehicle intelligence +0x78 task 0x1E2 (the autopilot task _TASK_VEHICLE_AUTOPILOT_TO_COORD builds and _TASK_VEHICLE_IS_AUTOPILOT_ACTIVE polls), returns +0x250, 0 if absent; story compares with 3. Window BLIP_COORDS < x < COLOR_FROM_NAME."
}
```
