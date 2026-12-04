---
ns: PED
aliases: ["_SET_GAME_AIM_RANGE_FOR_PED"]
confidence: rage.tools estimate low
---
## _SET_FORCED_FACING_ANGLE

```c
// 0x2190BED3ECEB9AE7
void _SET_FORCED_FACING_ANGLE(Ped p0, float p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04A8F850",
 "calls": 2,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "LOW: sports/game-ped component (as _SET_SPORTS_PED_DATA): finite float to +0xcb0 (dirty 2), bool as bit 3 of +0x10, then clears target slots +0xcd0/+0xd30; one of three exclusive target setters (angle<coords<object); facing noun guessed"
}
```
