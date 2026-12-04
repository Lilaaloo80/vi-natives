---
ns: PLAYER
aliases: ["_GET_PLAYER_FREE_AIM_CLOSEST_ENTITY"]
confidence: rage.tools iter2-medium
---
## _GET_PLAYER_IDEAL_AIM_TARGET

```c
// 0x13EB5E998516C3BA
BOOL _GET_PLAYER_IDEAL_AIM_TARGET(Player p0, Entity* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x045012C0",
 "calls": 27,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "local player weapon object +0xf80 of type 2..4 -> FUN_1402a6520(weapon,out,2) writes its current target entity; scripts compare it with a tagged ped while aiming a gun/melee. Window GetPlayerIdFrom.. < x < GET_PLAYER_INDEX. [RDR2 same native: _GET_PLAYER_FREE_AIM_CLOSEST_ENTITY] [RDR2 same native: _GET_PLAYER_FREE_AIM_"
}
```
