---
ns: PLAYER
aliases: ["_SET_PLAYER_VIEW_FOCUS_ENTITY"]
confidence: rage.tools iter2-medium
---
## _SET_PLAYER_WALK_AND_TALK_TARGET

```c
// 0xAE02983B35A67F71
void _SET_PLAYER_WALK_AND_TALK_TARGET(Player p0, Entity p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04508620",
 "calls": 2,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "Player branch where NPCs get TASK_FOLLOW_AND_CONVERSE_WITH_PED: comp +0x10c0 retargets +0x708 and copies a 0x28-byte params struct; null + 0x7AB3 clears. Follow can't sort here; SetPlayerVehicleDefense < x < _SET_PLAYER_WATCH_TARGET."
}
```
