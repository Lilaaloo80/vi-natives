---
ns: PED
aliases: ["_GET_PED_TASK_DATA_VALUE", "_GET_PED_STANCE_STATE"]
confidence: rage.tools estimate low
---
## _GET_PED_USE_ITEM_RECORD_STATE

```c
// 0x63A9D53D4780C66D
int _GET_PED_USE_ITEM_RECORD_STATE(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A85300",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: 144313540(ped,0,0,1) finds or creates the ped's record in manager DAT_149dc62c0 (shared with _SET_SPORTS_PED_DATA), returns its +0x10; scripts return unless it is 3, then check the held entity model. Sorts after 0xF380, before GET_PED_WAYPOINT_*."
}
```
