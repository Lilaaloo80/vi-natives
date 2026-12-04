---
ns: PED
aliases: ["_GET_NUM_ACTIVE_ENTRIES_FOR_PED"]
confidence: rage.tools iter2-medium
---
## _GET_NUM_ACTIVE_BULLET_BATCHES_FOR_PED

```c
// 0x480901571F47CE59
int _GET_NUM_ACTIVE_BULLET_BATCHES_FOR_PED(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A84B90",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Walks bullet table 0x1495871d8 (IS_BULLET_IN_AREA's), counts records whose firer +0x48 is ped and stamp +0x110 == frame-1. Scripts test ==1 beside TIME_SINCE_PED_LAST_SHOT. Twin 44A2 sums bullets; < GET_NUM_AVAILABLE_* neighbours."
}
```
