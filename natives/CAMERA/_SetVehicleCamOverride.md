---
ns: CAMERA
aliases: ["SET_REDUCE_VEHICLE_MODEL_BUDGET", "_SET_REDUCE_VEHICLE_MODEL_BUDGET"]
confidence: rage.tools iter1-medium
---
## _SET_VEHICLE_CAM_OVERRIDE

```c
// 0x1E41D470FA1C2965
void _SET_VEHICLE_CAM_OVERRIDE(BOOL toggle);
```

## Parameters
* **toggle**:

## Research
```json
{
 "rva": "0x03CD8AF0",
 "calls": 25,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Not SET_REDUCE_VEHICLE_MODEL_BUDGET: 0x03CD8AF0->0x143cdc760 writes byte +0xd9 of camera view-mode singleton 0x2b95ea5e (0x14510c780, shared with _IS_IN_FULL_FIRST_PERSON_MODE/0x94C7), never touches budget; sits after SetUnavailable* (0x03CD8AA0) before SET_VEHICLE_POPULATION."
}
```
