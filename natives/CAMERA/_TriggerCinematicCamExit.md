---
ns: CAMERA
confidence: rage.tools iter2-medium
---
## _TRIGGER_CINEMATIC_CAM_EXIT

```c
// 0x2C3F3E766539A5C9
void _TRIGGER_CINEMATIC_CAM_EXIT();
```

## Research
```json
{
 "rva": "0x03CD9730",
 "calls": 33,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "(): calls vfunc +0x48 of the cinematic director interface 0x144e76200 whose +0x18/+0x28 are IS_CINEMATIC_(IDLE_)CAM_RENDERING; 29 of 33 call sites run it only when IS_CINEMATIC_CAM_RENDERING. Sits before _TRIGGER_GAMEPLAY_CAM_RESET"
}
```
