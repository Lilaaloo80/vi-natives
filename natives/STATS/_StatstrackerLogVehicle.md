---
ns: STATS
aliases: ["_STATS_SERVICE_POST_VEHICLE_STATE"]
confidence: rage.tools estimate low
---
## _STATSTRACKER_LOG_VEHICLE

```c
// 0x5A5DB0DB968C7379
void _STATSTRACKER_LOG_VEHICLE(Any* p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04464D70",
 "calls": 4,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: resolves the vehicle ref and posts one message (14332ce00 fills it with the vehicle) to the stats queue 0x148568a78 / service 0x14a922f98; introairboat and robbergetvehicle call it when a mission vehicle stage starts or ends."
}
```
