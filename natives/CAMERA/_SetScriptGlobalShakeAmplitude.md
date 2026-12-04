---
ns: CAMERA
aliases: ["_SET_SCRIPT_CAM_SHAKE_AMPLITUDE"]
confidence: rage.tools iter1-medium
---
## _SET_SCRIPT_GLOBAL_SHAKE_AMPLITUDE

```c
// 0xCD53FC8437702511
void _SET_SCRIPT_GLOBAL_SHAKE_AMPLITUDE(float p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03CD8860",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "0x03CD8860->0x143cdcdc0 sets +0x30 amplitude on active shakes of script-cam director 0x1499fecf0 (+0x244/+0x248); arcadegamesurvivor.cs:64373 calls inside IS_SCRIPT_GLOBAL_SHAKING with STOP_SCRIPT_GLOBAL_SHAKING. win_hi SET_PED_WALLA_DENSITY (0x03CD8960) is a C++ bump."
}
```
