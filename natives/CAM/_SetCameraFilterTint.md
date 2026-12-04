---
ns: CAM
aliases: ["_SET_CAMERA_DOF_SETTINGS", "_SET_FOLLOW_PARTNER_PARAMS"]
confidence: rage.tools estimate low
---
## _SET_CAMERA_FILTER_TINT

```c
// 0x120682EEA28614CE
void _SET_CAMERA_FILTER_TINT(Any* p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04506210",
 "calls": 9,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: (struct*): passes the struct's RGBA vector +0x10 and float +0x20 to a camera system (0x149e24e70+0x1B8) and refreshes it; photo-mode code eases f_20 0.01..0.5 then calls _SET_PHOTO_MODE_FILTER_SETTINGS. Window forces SetA..SetH."
}
```
