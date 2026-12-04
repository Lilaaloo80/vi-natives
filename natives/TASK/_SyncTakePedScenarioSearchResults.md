---
ns: TASK
aliases: ["_SYNC_TRY_GET_PED_ITEMS", "_SYNC_TAKE_PED_QUEUED_ITEMS"]
confidence: rage.tools iter2-medium
---
## _SYNC_TAKE_PED_SCENARIO_SEARCH_RESULTS

```c
// 0x067B9E561DF371FB
BOOL _SYNC_TAKE_PED_SCENARIO_SEARCH_RESULTS(Ped p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04465990",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Ped comp (+0xb38 pending): false while pending; else appends each live 12-byte entry of +0xb58 as a scenario point (helper of _FIND_SCENARIO_POINTS_IN_VOLUME) to the array and clears it. story000 polls it after _START_PED_SCENARIO_AT_POINT."
}
```
