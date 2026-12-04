---
ns: PLAYER
aliases: ["GET_NPC_TAG_DRAW_DISTANCE", "_GET_LOOK_AT_DISTANCE_LIMITS"]
confidence: rage.tools estimate low
---
## _GET_LOOK_DIRECTION

```c
// 0x3531BD2E5850AD1F
Any _GET_LOOK_DIRECTION();
```

## Return value

## Research
```json
{
 "rva": "0x044FFFD0",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: returns the packed 2D vector at +0x990 of component 0x047008ED (zero if absent). Gamemodes treats 0,0 as unset, else atan2(-x,y) picks one of 8 radial slots, so a direction, not a limit. Between _GET_LOCKABLE_JOINT_STATE and _GET_MANAGED_LIGHT_AREA_*."
}
```
