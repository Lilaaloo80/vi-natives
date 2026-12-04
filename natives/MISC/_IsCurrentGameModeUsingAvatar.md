---
ns: MISC
aliases: ["_IS_AREA_SYSTEM_ACTIVE", "_IS_ENGINE_STATE_FLAG_SET"]
confidence: rage.tools estimate low
---
## _IS_CURRENT_GAME_MODE_USING_AVATAR

```c
// 0xE77C20FCE7C8AA9F
BOOL _IS_CURRENT_GAME_MODE_USING_AVATAR();
```

## Return value

## Research
```json
{
 "rva": "0x03C0D7D0",
 "calls": 275,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: bit 0 of byte +0x100 of the current game mode object 0x14aae3b70 (as _GET_CURRENT_GAME_MODE_HASH); 275 calls, scripts substitute Hash(\"player_avatar\") for the player character when set. Window HasEntityCollided..IsEntityAMission."
}
```
