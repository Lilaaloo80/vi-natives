---
ns: STATS
aliases: ["_STATS_SERVICE_POST_EVENT", "_STATSTRACKER_CHARACTER_READY"]
confidence: rage.tools estimate low
---
## _STATS_UPDATE_PLAYER_CHARACTER

```c
// 0xBF3069C76266230D
void _STATS_UPDATE_PLAYER_CHARACTER();
```

## Research
```json
{
 "rva": "0x04464C30",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: () posts empty stats message (ctor 14332d050); story000 calls it right after the protagonist set-up succeeds, before branching on player_lucia/jason; exe order puts it between STATS_UPDATE_OVERALL_* and STATS_UPDATE_RECORD_*"
}
```
