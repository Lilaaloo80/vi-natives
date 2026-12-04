---
ns: CAMERA
aliases: ["_FORCE_CINEMATIC_CAM_THIS_UPDATE"]
confidence: rage.tools iter1-medium
---
## _FORCE_CINEMATIC_CAM_RENDERING

```c
// 0xD505EC79F6B13A40
void _FORCE_CINEMATIC_CAM_RENDERING(BOOL p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03CD0890",
 "calls": 130,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x03CD0890->143ce3370 sets +0x3f6|=0x40, +0x3f7 bit0=toggle, +0x3f9 bit1=b1 on camCinematicDirector 0x1498c1478 (IS_CINEMATIC_CAM_RENDERING reads +0x3f6 bit0). 130 calls toggling (1,0)/(0,0) on state enter/exit and when IS_CINEMATIC_CAM_RENDERING; 2 bools != 1-arg official."
}
```
