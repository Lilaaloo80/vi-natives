---
ns: PLAYER
aliases: ["_SET_PLAYER_PLANE_FOLLOW_VEHICLE"]
confidence: rage.tools iter2-medium
---
## _SET_PLAYER_POSITION_OFFSET_FROM_VEHICLE

```c
// 0x653DF80E741CFB2E
BOOL _SET_PLAYER_POSITION_OFFSET_FROM_VEHICLE(Player p0, Vehicle p1, Vector3 p2, float p3, float p4);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:

## Return value

## Research
```json
{
 "rva": "0x04508180",
 "calls": 6,
 "arg_cells": 7,
 "return_cells": 1,
 "evidence": "Twin of _CLEAR_PLAYER_POSITION_OFFSET_FROM_VEHICLE: writes the same player-info +0x10a0 fields +0x46a0 target, +0x46b0 offset (z default 10), clamp(f,0,1), max(f,15), or pushes them into the player vehicle's autopilot task; true when set."
}
```
