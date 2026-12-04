---
ns: STATS
aliases: ["_STAT_SESSION_RESET", "_STAT_REGISTER_PLAYER_ARRESTED"]
confidence: rage.tools r1-medium
---
## _STAT_PLAYER_ARRESTED

```c
// 0x63EE61069DF5807A
void _STAT_PLAYER_ARRESTED();
```

## Research
```json
{
 "rva": "0x04464550",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "No-arg stats event in the arrest branch beside _SET_PLAYER_STATE_ARRESTED and _CAPTURE_PLAYER_POSITION. REGISTER broke PartnerActivityStart<x<PoolGameExit; the third blind reading's name fits."
}
```
