---
ns: PLAYER
aliases: ["IS_PLAYER_ONLINE", "_IS_PLAYER_IN_WANTED_VEHICLE"]
confidence: rage.tools estimate low
---
## _IS_PLAYER_IN_VEHICLE_USING_AUTO_DRIVE

```c
// 0xBD224F14ACBC17C1
BOOL _IS_PLAYER_IN_VEHICLE_USING_AUTO_DRIVE();
```

## Return value

## Research
```json
{
 "rva": "0x04503260",
 "calls": 11,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: local player's vehicle control task (0x224..0x226 by type, same as 0xEC17) byte +0x2D4 == 2; scripts require it false before engaging (with 0xEC17) and bail when true or a cinematic cam renders. State 2 meaning guessed."
}
```
