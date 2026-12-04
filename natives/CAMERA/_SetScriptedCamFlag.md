---
ns: CAMERA
confidence: rage.tools iter1-medium
---
## _SET_SCRIPTED_CAM_FLAG

```c
// 0x3F742D3AE00F6D4C
void _SET_SCRIPTED_CAM_FLAG(Cam p0, int p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03CD88B0",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x03CD88B0->0x143cdccd0 validates Cam in script-cam director 0x1499fecf0 and sets/clears (flag&1) in cam +0x354; called (cam,1,1) after ATTACH_CAM_TO_PED_BONE/SET_CAM_FOV. Sorts between SetScriptGlobal* and SetSeconds*; win_hi SET_PED_WALLA_DENSITY (0x03CD8960) is a C++ bump."
}
```
