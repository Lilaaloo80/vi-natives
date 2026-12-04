---
ns: PLAYER
aliases: ["RESET_WANTED_LEVEL_HIDDEN_ESCAPE_TIME", "_RESET_WANTED_LEVEL_HIDDEN_ESCAPE_TIME"]
confidence: rage.tools iter1-medium
---
## _RESTORE_PLAYER_STATE_HASH

```c
// 0xDAAF288E4A0E2383
void _RESTORE_PLAYER_STATE_HASH(Player p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04505E70",
 "calls": 7,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "0x04505E70->FUN_144512d80: resets local player comp 0x33 +0xc0c to default DAT_14a9ad988; exact counterpart of _OVERRIDE_PLAYER_STATE_HASH (0xFB9613A8A15AECAF writes hash 0x5F6F612F to +0xc0c); billionairewheelchairescape cleanup after flag 789. Not wanted escape time."
}
```
