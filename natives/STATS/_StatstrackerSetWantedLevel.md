---
ns: STATS
aliases: ["_STATS_SERVICE_SET_LEVEL", "_STATSTRACKER_SET_LEVEL"]
confidence: rage.tools iter2-medium
---
## _STATSTRACKER_SET_WANTED_LEVEL

```c
// 0xA515C2FD7B30A88F
void _STATSTRACKER_SET_WANTED_LEVEL(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04464DD0",
 "calls": 6,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Posts {value,1} to stats tracker queue 0x14a922f98; shared.cs calls it only when f_138 changes, f_138 = _GET_WANTED_INCIDENT_INFO f_4C (wanted level), max kept in f_13C. Window STAT_SET_CHEAT_IS_ACTIVE..STOP_PLAYER_SWITCH."
}
```
