---
ns: STATS
aliases: ["_FACTION_SET_STATE", "_FACTION_ADD_EVENT"]
confidence: rage.tools estimate low
---
## _FACTION_COMPOUND_METRIC_RESET

```c
// 0xA1CFFEF1A3F42846
void _FACTION_COMPOUND_METRIC_RESET(Hash p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04468D20",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: pooled metric command (ctor 14332e8c0) pushed on queue 0x14a922f98 like _FACTION_COMPOUND_METRIC_COMPLETED/PROGRESS (ctors 14332e820..880); shared.cs sends it on compound event 9 with faction mapped to criminal. Event noun a guess."
}
```
