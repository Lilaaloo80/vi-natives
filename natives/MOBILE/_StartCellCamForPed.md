---
ns: MOBILE
aliases: ["_START_PED_SELECTOR_TASK"]
confidence: rage.tools r1-medium
---
## _START_CELL_CAM_FOR_PED

```c
// 0x9D116AD25640C507
BOOL _START_CELL_CAM_FOR_PED(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04C17B70",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Needs item-interaction state +0xa88==1 as 954E _CAN_PED_START_CELL_CAM, builds a task with the held phone (+0x550). Only call: if 954E && 6B35 then this, then reads cell-cam lens/filter index and counts. Twin of _EXIT_CELL_CAM_FOR_PED; unsorted sub-block."
}
```
