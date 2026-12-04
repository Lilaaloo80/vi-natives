---
ns: VEHICLE
aliases: ["_IS_VEHICLE_TASK_BLOCKED"]
confidence: rage.tools estimate low
---
## _IS_VEHICLE_STOPPED_AND_BLOCKED

```c
// 0x684CDB00D4E6FA8F
BOOL _IS_VEHICLE_STOPPED_AND_BLOCKED(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044C0CC0",
 "calls": 5,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: TRUE when driver AI state machine +0x1320 is idle or in state 0xb, else the vehicle's active drive task +0x334 bit 0, else its subtask +0x298 > 2; policechopperhunt then gives TASK_VEHICLE_DRIVE_WANDER; window RunningScriptTask..StuckOnShore"
}
```
