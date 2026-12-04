---
ns: STATS
aliases: ["_FILTER_SCENARIO_TYPES"]
confidence: rage.tools iter1-medium
---
## _FACTION_COMPOUND_METRIC_UPDATE

```c
// 0xEC879BE0CF4540DF
void _FACTION_COMPOUND_METRIC_UPDATE(Hash p0, Hash p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x0445D640",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x0445D640->0x04487060->0x143335590 sibling of 0X56AB15273612967B: queues pooled metric command (ctor 0x14332e5d0) on 0x14a922f98. shared.cs:1533131 passes (factionHash,compoundHash,val); not END_BEING_BOSS. Sorts after 56AB in ENABLE_SWITCH..FIND_SCENARIO."
}
```
