---
ns: CAMERA
aliases: ["DISABLE_CAM_DYNAMIC_EFFECT"]
confidence: rage.tools iter2-medium
---
## _DISABLE_CAM_ATTACHMENT

```c
// 0x9302CBE369889FFA
void _DISABLE_CAM_ATTACHMENT(Cam p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03CD0180",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Resolves cam (DOES_CAM_EXIST lookup), unlinks and frees the 0x70-byte attach record at cam+0xd0 that _CAM_ATTACH_TO_ENTITY_OFFSET/_AT_CURRENT_POSITION allocate, nulls it. Window DETACH_CAM..DOES_CAM_EXIST; verb inferred"
}
```
