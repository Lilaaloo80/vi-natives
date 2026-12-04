---
ns: STATS
aliases: ["_GANG_COMPOUND_METRIC_A", "_FACTION_COMPOUND_METRIC_A"]
confidence: rage.tools iter2-medium
---
## _FACTION_COMPOUND_METRIC_COMPLETED

```c
// 0xEA14A239DDF47B1B
void _FACTION_COMPOUND_METRIC_COMPLETED(Hash p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x0445D960",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Queues pooled metric cmd (ctor 14332e850) on metric queue 14a922f98 like _FACTION_COMPOUND_METRIC_EVENT. shared.cs sends it when the compound has no unresolved targets, or after a target when all activities are rewarded."
}
```
