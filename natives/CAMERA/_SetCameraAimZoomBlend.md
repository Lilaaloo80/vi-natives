---
ns: CAMERA
aliases: ["_SET_CAMERA_EFFECT_STRENGTH"]
confidence: rage.tools iter1-high
---
## _SET_CAMERA_AIM_ZOOM_BLEND

```c
// 0xFA5A25197421F11B
void _SET_CAMERA_AIM_ZOOM_BLEND(float p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03CD6850",
 "calls": 9,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Setter twin of CAMERA::_GET_CAMERA_AIM_ZOOM_BLEND (0x026AE368712401DA): 0x03CD6850->0x143cde730 clamps float [0,1] to +0x104 of aim-cam singleton 0x9BE3C0BC; billionairepenthouse.cs:24677-24708 lerps getter into this; fits SET_CAM_ROT..SET_CINEMATIC_CAM_SHAKE_AMPLITUDE."
}
```
