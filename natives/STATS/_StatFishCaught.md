---
ns: STATS
confidence: rage.tools iter2-medium
---
## _STAT_FISH_CAUGHT

```c
// 0x214712413F4F66B0
void _STAT_FISH_CAUGHT(Ped p0, Hash p1, float p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04463730",
 "calls": 1,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "Resolves the ped, maps it to its stats-tracker id (14332b840) and posts stat event via 143334fd0; story000 passes the fish ped, a size-class hash (6 cases) and weight/0.45359 (pounds). Sorts _STAT_EQUIPMENT_USED < x < _STAT_FISH_WEIGHED."
}
```
