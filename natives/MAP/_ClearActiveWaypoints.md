---
ns: MAP
aliases: ["_CLEAR_ACTIVE_PLAYER_ENTRIES"]
confidence: rage.tools iter2-medium
---
## _CLEAR_ACTIVE_WAYPOINTS

```c
// 0x70FC2BB90F213B00
void _CLEAR_ACTIVE_WAYPOINTS(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044FCF20",
 "calls": 5,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Waypoint manager (SharedBy29, used by SET_WAYPOINT_OFF/_PLAYER_MARK_WAYPOINT_TO_COORD): type 0 removes every 0xC0 waypoint at +0x30, type 1 those at +0x360, same type arg as _PLAYER_MARK_WAYPOINT_TO_COORD; gamemodes calls it in that native's else branch."
}
```
