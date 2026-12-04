---
ns: VEHICLE
aliases: ["_SET_VEHICLE_DRIVER_AI_RESET"]
confidence: rage.tools estimate low
---
## _STOP_ALL_VEHICLE_BEHAVIOURS

```c
// 0x0261F9CB4CC307DC
void _STOP_ALL_VEHICLE_BEHAVIOURS(Vehicle p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044BD050",
 "calls": 6,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: vehicle AI component (144e24670): stops each of 30 active slots, clears 0xd8-byte lists and timers, sets +0x3023; lifeguardtower calls it right after _CLEAR_VEHICLE_TASKS_IMMEDIATELY before halting. Window STOP_ACTIVE..STOP_EVENTS"
}
```
