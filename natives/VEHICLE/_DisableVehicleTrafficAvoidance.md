---
ns: VEHICLE
confidence: rage.tools estimate low
---
## _DISABLE_VEHICLE_TRAFFIC_AVOIDANCE

```c
// 0x2028E822EB5D2B44
void _DISABLE_VEHICLE_TRAFFIC_AVOIDANCE(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A80AB0",
 "calls": 13,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: toggles bit 28 of driver-AI component (144e24670) +0x10 with change event 0x1c; datahack chase sets it with SET_VEHICLE_IS_RACING and TASK_VEHICLE_DRIVE_TO_DESTINATION, toggled by volume. Noun guessed."
}
```
