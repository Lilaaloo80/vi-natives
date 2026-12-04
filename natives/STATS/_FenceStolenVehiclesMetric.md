---
ns: STATS
aliases: ["_FINALISE_CARRIED_ENTITY", "_FINALIZE_SCRIPT_HANDLE"]
confidence: rage.tools iter2-stub
---
## _FENCE_STOLEN_VEHICLES_METRIC

```c
// 0xD718021CFCC036E7
void _FENCE_STOLEN_VEHICLES_METRIC(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x0445D690",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Stub: handler takes the script lock and ignores its argument. shared.cs calls it with the summed sale value of stolen vehicles (IS_VEHICLE_STOLEN) when > 0; neighbours are STATS _FACTION_COMPOUND_METRIC_*. Name is a guess."
}
```
