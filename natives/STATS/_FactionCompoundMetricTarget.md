---
ns: STATS
aliases: ["_GANG_COMPOUND_METRIC_STATE", "_FACTION_COMPOUND_METRIC_STATE"]
confidence: rage.tools iter2-medium
---
## _FACTION_COMPOUND_METRIC_TARGET

```c
// 0x84A07D673D6789C5
void _FACTION_COMPOUND_METRIC_TARGET(Hash p0, Hash p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x0445DA00",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Pooled metric cmd (ctor 14332e880 keeps int +0x20) on queue 14a922f98. shared.cs passes p2 after matching it against _GET_TARGETS_OF_COMPOUND entries, right after _FACTION_COMPOUND_METRIC_EVENT; so a target id."
}
```
