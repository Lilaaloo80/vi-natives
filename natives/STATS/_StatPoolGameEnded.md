---
ns: STATS
aliases: ["_STAT_TABLE_GAME_EVENT", "_STAT_RECORD_TABLE_GAME_EVENT"]
confidence: rage.tools estimate low
---
## _STAT_POOL_GAME_ENDED

```c
// 0xC42F5B30F87E8D0F
void _STAT_POOL_GAME_ENDED(int p0, BOOL p1, BOOL p2, BOOL p3, int p4);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:

## Research
```json
{
 "rva": "0x04464590",
 "calls": 2,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "LOW: posts stats event via 143334410 (hash + flags); only pool script 0x9EDAAB12 calls it at game end (hash,won,flag,0,x) and on quit (hash,0,0,1,x). Record > Pool broke the Partner..PoolGameExit run; now fits beside POOL_GAME_EXIT/RESET."
}
```
