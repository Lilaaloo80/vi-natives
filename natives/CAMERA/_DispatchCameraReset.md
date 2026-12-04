---
ns: CAMERA
aliases: ["_DISABLE_PLAYER_TARGETING", "_DISPATCH_TOGGLE_TO_LISTENERS"]
confidence: rage.tools estimate low
---
## _DISPATCH_CAMERA_RESET

```c
// 0x3F7352F891FCAF8B
void _DISPATCH_CAMERA_RESET(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03CDA780",
 "calls": 14,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: (bool) finds service 0xC13AB22C in registry 0x14ab83cb8 (also read by camera natives) and calls vfunc+8(bool,0) on each listener; 12/14 calls pass 1 after warps, SET_FOLLOW_PED_CAM_VIEW_MODE, _RESET_GAMEPLAY_CAM_HEADING_AND_PITCH."
}
```
