---
ns: STATS
aliases: ["_STAT_TABLE_GAME_EXIT", "_STAT_RECORD_TABLE_GAME_EXIT"]
confidence: rage.tools iter2-medium
---
## _STAT_POOL_GAME_EXIT

```c
// 0x92401802BD470FED
void _STAT_POOL_GAME_EXIT(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04464600",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Posts one-int event 0xba via 143334350; 0x9EDAAB12 pool cleanup (after TASK_CLEAR_LOOK_AT) passes the table game HashString also given to 0xC42F; sorts before _STAT_POOL_GAME_RESET."
}
```
