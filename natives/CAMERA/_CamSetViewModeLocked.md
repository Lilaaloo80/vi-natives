---
ns: CAMERA
aliases: ["_CAP_PED_POPULATION_BUDGET", "_CAMERA_SET_SCRIPT_CONTROLLED_VIEW"]
confidence: rage.tools estimate low
---
## _CAM_SET_VIEW_MODE_LOCKED

```c
// 0x4A6B5CCCEFA7811A
void _CAM_SET_VIEW_MODE_LOCKED(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03CCDCE0",
 "calls": 62,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: view-mode singleton 0x2b95ea5e: owner slot +0xa8=0 and +0xec=1; off clears only if owner 0 (+0xd6=0). _FORCE_GAMEPLAY_CAM_HEADING_LIMITS takes the same slot as owner 2. Scripts set it when IS_FIRST_PERSON_CAMERA_ACTIVE. Sorts after _CAM_SET_SCRIPTED_*."
}
```
