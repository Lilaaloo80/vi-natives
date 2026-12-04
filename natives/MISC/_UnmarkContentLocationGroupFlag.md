---
ns: MISC
aliases: ["SET_CAM_VIEW_MODE_FOR_CONTEXT", "_UNLOCK_NAMED_FLAG"]
confidence: rage.tools estimate low
---
## _UNMARK_CONTENT_LOCATION_GROUP_FLAG

```c
// 0xAE2AA13AB3174218
void _UNMARK_CONTENT_LOCATION_GROUP_FLAG(Hash p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03CD9B90",
 "calls": 4,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: 143cdb680 finds the 0x70-byte row at 0x149e250a8 whose name hash matches and clears bit flag of mask +0x50; clear twin of 0x46CA, coastguardstealhelis unmarks 1,4,3,6 of 0xE8E19F36 on cleanup. Sorts after _UNLOAD_CAMERA_DATA_DICT."
}
```
