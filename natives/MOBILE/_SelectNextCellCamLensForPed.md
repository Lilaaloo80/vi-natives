---
ns: MOBILE
aliases: ["_UPDATE_PED_SELECTOR_NEXT", "_REQUEST_PED_TASK_SELECTION_NEXT"]
confidence: rage.tools iter2-medium
---
## _SELECT_NEXT_CELL_CAM_LENS_FOR_PED

```c
// 0x6ACBD6952CABDC9E
BOOL _SELECT_NEXT_CELL_CAM_LENS_FOR_PED(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04C17D60",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Cell-cam task: if lens list (+0x248/+0x25c) has >=2 entries sets request bit 0x02 in +0x130; gamemodes calls it on input 0x6136D07B (same as filter next) then rereads GET_CELL_CAM_LENS_INDEX/NUM_LENSES. Twin of 0x024B."
}
```
