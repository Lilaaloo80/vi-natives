---
ns: MOBILE
aliases: ["_UPDATE_PED_SELECTOR_PREVIOUS", "_REQUEST_PED_TASK_SELECTION_PREVIOUS"]
confidence: rage.tools iter2-medium
---
## _SELECT_PREVIOUS_CELL_CAM_LENS_FOR_PED

```c
// 0x024B350665F335D4
BOOL _SELECT_PREVIOUS_CELL_CAM_LENS_FOR_PED(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04C17E40",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Same helper as 0x6ACB with arg 0: sets request bit 0x04 in cell-cam task +0x130 when >=2 lenses; gamemodes calls it on input 0x44958A39 (filter-previous input) then rereads GET_CELL_CAM_LENS_INDEX/NUM_LENSES."
}
```
