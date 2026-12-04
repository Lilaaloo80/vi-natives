---
ns: CAMERA
confidence: rage.tools estimate low
---
## _SET_LOOK_SENSITIVITY_SCALE

```c
// 0xD4A6336CBA38DA2B
void _SET_LOOK_SENSITIVITY_SCALE(float p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03CD7730",
 "calls": 6,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: clamps to (0,3] (<=0 -> 1.0), stores +0x334 of registry object 0x52d766ba (0x340-byte class in the 0x1442 camera code). clublaunchparty sets 2.5 for a scripted fist fight, 1.0 after. Sorts _SET_LENS_MODEL_OF_CAM < x."
}
```
