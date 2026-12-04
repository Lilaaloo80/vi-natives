---
ns: MISC
aliases: ["GET_HEALTH_DATA", "_GET_GAME_STATE_HASHES"]
confidence: rage.tools iter2-medium
---
## _GET_GAME_MODE_CONFIG_HASHES

```c
// 0x3DD1902544B361DE
void _GET_GAME_MODE_CONFIG_HASHES(Any* p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C0ADA0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Appends every key (dword +0x10 of 0x28-byte entries) of the game-mode manager 0x14aae3b70 +0x30/+0x38 map, the map _IS_GAME_MODE_CONFIG_FLAG_SET looks up, to a HashString[]; shared.cs matches a name against it after Current/null. Gallery < x < Gang"
}
```
