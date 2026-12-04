---
ns: STATS
aliases: ["_STATS_SERVICE_POST_VEHICLE_ITEMS"]
confidence: rage.tools estimate low
---
## _STATSTRACKER_LOG_VEHICLE_ITEMS

```c
// 0x201C89D2F95C87FB
void _STATSTRACKER_LOG_VEHICLE_ITEMS(Any* p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04464D10",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: resolves the vehicle ref, posts its vehicle item (+0x140, award-table check 0x43B7248B Awards) and every item of its inventory component (+0x304 list) to the stats queue 0x148568a78; shared.cs calls it when p4 is 1 or 2."
}
```
