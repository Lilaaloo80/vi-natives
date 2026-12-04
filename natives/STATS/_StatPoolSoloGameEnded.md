---
ns: STATS
aliases: ["_STAT_TABLE_GAME_WON_SOLO", "_STAT_RECORD_TABLE_GAME_SOLO"]
confidence: rage.tools estimate low
---
## _STAT_POOL_SOLO_GAME_ENDED

```c
// 0x23F90D5DC9C26249
void _STAT_POOL_SOLO_GAME_ENDED(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04464690",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: 14447c3a0 posts the same event as 0xC42F (_STAT_POOL_GAME_ENDED) with fixed flags (1,0,0,1,0); only caller is the pool script when mode == Hash(solo). Renamed from RECORD_TABLE_GAME_SOLO to sort PoolGameReset < x < RaceFinished."
}
```
