---
ns: CAMERA
aliases: ["_SET_CAM_DOF_PARAMS", "_SET_DOF_PARAMS_FOR_CAM"]
confidence: rage.tools exe-ghidra-medium
---
## _SET_CUSTOM_CAM_DOF_PARAMS

```c
// 0x0B0E404D1B486BA1
void _SET_CUSTOM_CAM_DOF_PARAMS(Cam cam, Any* params);
```

## Parameters
* **cam**:
* **params**:

## Research
```json
{
 "rva": "0x03CD6B10",
 "calls": 17,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Validates cam id (SharedBy51_DetachCam), copies {int, floats, bytes} from the script struct into the cam's DOF block +0x280 (FUN_144164ce0); dump calls it _SET_CAM_DOF_PARAMS (out of window), paired with _CLEAR_CAM_DOF_PARAMS. [RDR2 same native: _SET_CAM_DOF_PARAMS] [RDR2 same native: _SET_CAM_DOF_PARAMS] [RDR2 same na"
}
```
