---
ns: PLAYER
aliases: ["_IS_PLAYER_SWITCH_ALLOWED", "_IS_PLAYER_ONLINE"]
confidence: rage.tools iter1-medium
---
## _IS_PLAYER_SPAWNED

```c
// 0x46FD9602CCD0A14E
BOOL _IS_PLAYER_SPAWNED();
```

## Return value

## Research
```json
{
 "rva": "0x0445FDB0",
 "calls": 5,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "0x0445FDB0->0x00229100 returns byte 0x14aa552d0, set to 1 by 0X098B4FCD5AC5BBC7 right after initial player placement in gamemodes.cs:312593 (checked at :312550, :37967, story000:211567). Not GTA5 IS_PLAYER_ONLINE; sorts in IS_PED_USING_THIS_SCENARIO..IS_PLAYER_SWITCH_IN_PROGRESS."
}
```
