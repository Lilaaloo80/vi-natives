---
ns: MOBILE
aliases: ["_UPDATE_PED_SELECTOR_ALT", "_REQUEST_PED_SELECTION_CYCLE"]
confidence: rage.tools iter2-medium
---
## _CYCLE_CELL_CAM_FILTER_FOR_PED

```c
// 0x53FA6326711A0183
BOOL _CYCLE_CELL_CAM_FILTER_FOR_PED(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04C17CF0",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Cell-cam task (getter shared with GET_CELL_CAM_FILTER_INDEX): if filter list +0x248 has >=2 entries sets request bit 0x08 (true) or 0x10 (false) in +0x130; gamemodes passes 1/0 on opposite inputs then rereads FILTER_INDEX/NUM_FILTERS."
}
```
