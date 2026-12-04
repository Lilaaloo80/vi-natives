---
ns: STATS
aliases: ["_STATS_IS_GAME_MODE_ACTIVE"]
confidence: rage.tools exe-ghidra-medium
---
## _STAT_MODE_IS_ACTIVE

```c
// 0x964673CA0A45364F
BOOL _STAT_MODE_IS_ACTIVE(Hash gameMode);
```

## Parameters
* **gameMode**:

## Return value

## Research
```json
{
 "rva": "0x044648E0",
 "calls": 5,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "(hash) -> bool: 145e51950 searches the hash list at service 0x14a922f98 +0x40 (count +0x68) and returns whether the hash is present; gamemodes guards mode-specific stat writes with it"
}
```
