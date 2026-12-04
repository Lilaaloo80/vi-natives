---
ns: VEHICLE
confidence: rage.tools estimate low
---
## _SET_RANDOM_VEHICLE_WANDER_ENABLED

```c
// 0x92D2F165D48A28BA
void _SET_RANDOM_VEHICLE_WANDER_ENABLED(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A91020",
 "calls": 17,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: adds component 0x30023 when enabling, sets its +0x10 bit0 and AI-flags bit 23 (notify 0x37); scripts set 1 right after TASK_VEHICLE_DRIVE_WANDER and 0 before re-tasking. Window > SET_RANDOM_VEHICLE_DENSITY.."
}
```
