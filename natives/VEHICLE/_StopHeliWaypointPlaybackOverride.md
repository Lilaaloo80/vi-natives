---
ns: VEHICLE
aliases: ["_STOP_HELI_TASK_OVERRIDE"]
confidence: rage.tools estimate low
---
## _STOP_HELI_WAYPOINT_PLAYBACK_OVERRIDE

```c
// 0x559F02CA6A239557
void _STOP_HELI_WAYPOINT_PLAYBACK_OVERRIDE(Vehicle p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044BD0F0",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: heli/blimp (+0xFA 5..6) task 0x1FF float +0x878 = -1.0, the clear twin of 0x1003 which writes the same field; called at a waypoint coord before TASK_VEHICLE_FOLLOW_WAYPOINT_RECORDING. Noun guessed"
}
```
