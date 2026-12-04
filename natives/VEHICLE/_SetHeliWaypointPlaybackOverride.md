---
ns: VEHICLE
aliases: ["_SET_HELI_WAYPOINT_PLAYBACK_SCALE"]
confidence: rage.tools estimate low
---
## _SET_HELI_WAYPOINT_PLAYBACK_OVERRIDE

```c
// 0x1003CB0EF3DBFA1A
void _SET_HELI_WAYPOINT_PLAYBACK_OVERRIDE(Vehicle p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044C32D0",
 "calls": 11,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: heli/blimp (+0xFA 5..6) task 0x1FF float +0x878 = value (0x559F resets it to -1); scripts pass 1.0 each frame while following a waypoint recording beside _SET_HELI_WAYPOINT_SPEED_MULTIPLIER. Noun guessed"
}
```
