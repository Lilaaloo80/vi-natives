---
ns: PED
aliases: ["_SET_GAME_AIM_TARGET_FOR_PED"]
confidence: rage.tools estimate low
---
## _SET_FORCED_FACING_COORDS

```c
// 0x6A27F4C73C40C1A5
void _SET_FORCED_FACING_COORDS(Ped p0, Vector3 p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A8F8B0",
 "calls": 9,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "LOW: same sports/game-ped component: finite vector to +0xca0 (dirty 1), clears entity target slots +0xcd0/+0xd30; sibling of _SET_FORCED_FACING_ANGLE/_OBJECT; script passes a stored position on PLAYER_PED_ID; noun guessed"
}
```
