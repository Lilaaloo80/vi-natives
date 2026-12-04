---
ns: CAMERA
confidence: rage.tools iter2-medium
---
## _OVERRIDE_NEXT_GAMEPLAY_CAM_HEADING_AND_PITCH

```c
// 0xAE5F26A1F7F1B0E8
void _OVERRIDE_NEXT_GAMEPLAY_CAM_HEADING_AND_PITCH(float p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04460A60",
 "calls": 4,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Wraps heading to -pi..pi, stores it and the 2nd float (0 or pi/2) at 0x1476d4bf4/bf8 inside the short-switch object 0x1476d4b90; story scripts call it just before switching character. Window OVERRIDE_LODSCALE_THIS_FRAME..PED_HAS_USE_SCENARIO_TASK"
}
```
