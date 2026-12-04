---
ns: STATS
aliases: ["_STAT_TABLE_GAME_RESET", "_STAT_RECORD_TABLE_GAME_RESET"]
confidence: rage.tools iter1-medium
---
## _STAT_POOL_GAME_RESET

```c
// 0xFB870C704E8CBA5D
void _STAT_POOL_GAME_RESET();
```

## Research
```json
{
 "rva": "0x04464650",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "0x04464650->0x0447c3d0 posts empty stats event (ctor 0x14332e350) to pool 0x148568a78. Single caller 0x9EDAAB12:160924 (pool minigame, Hash('black')/Hash('solo')) calls it when flag 16384 is set without 32 on round reset; sorts in STAT_POOL_* block after PLAYER before RACE."
}
```
