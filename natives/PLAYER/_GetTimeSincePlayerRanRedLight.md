---
ns: PLAYER
confidence: rage.tools iter1-medium
---
## _GET_TIME_SINCE_PLAYER_RAN_RED_LIGHT

```c
// 0x1AD78A0216DC5A93
int _GET_TIME_SINCE_PLAYER_RAN_RED_LIGHT(Player p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04502360",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "1445160b0 returns gameTimeMs (0x14abbef40) - *(int*)(*(ptr*)(ped+0x10a0)+0x3658), same CPlayerInfo timer block as GET_TIME_SINCE_PLAYER_HIT_VEHICLE; gamemodes.story000.cs:331266 weights +10 among 6 driving offences. Not GET_UNIQUE_INT_FOR_PLAYER."
}
```
