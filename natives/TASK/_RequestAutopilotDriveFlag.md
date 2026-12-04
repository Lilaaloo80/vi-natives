---
ns: TASK
aliases: ["_REMOVE_VEHICLE_AUTOPILOT_SPEED_LIMIT", "_REQUEST_BEHAVIOUR_FLAG_ON_VEHICLE"]
confidence: rage.tools iter1-medium
---
## _REQUEST_AUTOPILOT_DRIVE_FLAG

```c
// 0x56E97964CDFBF2A6
void _REQUEST_AUTOPILOT_DRIVE_FLAG(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044C2280",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x044C2280->0x044f1e50: vehicle AI comp 0x2c task 0x1E2 (autopilot): toggles bit 1 of +0x25c and flag 0x40000 of subtask 0x1D2 +0x270; story calls (veh,1) right after _TASK_VEHICLE_AUTOPILOT_TO_COORD(256.0f); NOT REMOVE_VEHICLE_MOD."
}
```
