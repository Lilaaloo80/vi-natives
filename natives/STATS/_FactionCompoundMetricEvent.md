---
ns: STATS
aliases: ["_FILL_SCENARIO_POINT_DATA"]
confidence: rage.tools iter1-medium
---
## _FACTION_COMPOUND_METRIC_EVENT

```c
// 0x56AB15273612967B
void _FACTION_COMPOUND_METRIC_EVENT(Hash p0, Hash p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x0445D5F0",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x0445D5F0->0x04487070->0x143335690 allocates from pool 0x148568a78 (ctor 0x14332e600) and queues on metric queue 0x14a922f98. shared.cs:1533178 passes (factionHash,compoundHash,val); not GTA5 END_BEING_BOSS. Sorts in ENABLE_SWITCH..FIND_SCENARIO."
}
```
