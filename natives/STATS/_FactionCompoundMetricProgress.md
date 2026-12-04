---
ns: STATS
aliases: ["_GANG_COMPOUND_METRIC_B", "_FACTION_COMPOUND_METRIC_B"]
confidence: rage.tools estimate low
---
## _FACTION_COMPOUND_METRIC_PROGRESS

```c
// 0x95A9533DC8877A64
void _FACTION_COMPOUND_METRIC_PROGRESS(Hash p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x0445D9B0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: same pooled metric family (ctor 14332e820) on queue 14a922f98; shared.cs sends it first on compound event 4, before testing unresolved targets for 0xEA14. Event meaning unknown; subblock boundary, order EA14<95A9<84A0."
}
```
