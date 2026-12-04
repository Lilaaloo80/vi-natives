---
ns: CAMERA
aliases: ["_CUSTOM_GAMEPLAY_CAM_SET_RELATIVE_HEADING_AND_PITCH"]
confidence: rage.tools iter2-medium
---
## _CUT_GAMEPLAY_CAM_TO_RELATIVE_HEADING_AND_PITCH

```c
// 0x19A22EB794602C16
void _CUT_GAMEPLAY_CAM_TO_RELATIVE_HEADING_AND_PITCH(float p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03CD0020",
 "calls": 81,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "143ce3db0 = 14422ce20(heading,0,0) + 14422cfc0(pitch,0,0): _CAM_SET_GAMEPLAY_RELATIVE_HEADING_AND_PITCH with blend fixed 0 (that one takes 0/0.5/1.5). Window CREATE_CAMERA..DESTROY_CAM, after _CREATE_SCRIPT_SINGLETON; CUT verb inferred."
}
```
