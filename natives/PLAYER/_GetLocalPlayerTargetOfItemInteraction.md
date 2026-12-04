---
ns: PLAYER
aliases: ["_GET_LOCAL_PLAYER_MOUNTED_ENTITY"]
confidence: rage.tools iter2-medium
---
## _GET_LOCAL_PLAYER_TARGET_OF_ITEM_INTERACTION

```c
// 0xBD8101C828AA9FE6
BOOL _GET_LOCAL_PLAYER_TARGET_OF_ITEM_INTERACTION(Player p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x044FFEA0",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Local player only: finds the ped's item interaction (FUN_144f3e9a0), needs flag 0x20, then writes the player's +0x10E8 interaction target or the interaction's +0x7A0 handle to out. Club scripts compare it with a seat entity. After GetLocalPlayerLight.."
}
```
