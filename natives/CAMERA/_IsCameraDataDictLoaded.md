---
ns: CAMERA
aliases: ["_IS_CAM_DATA_DICT_LOADED"]
confidence: rage.tools exe-ghidra
---
## _IS_CAMERA_DATA_DICT_LOADED

```c
// 0x1A708DE222F483A5
BOOL _IS_CAMERA_DATA_DICT_LOADED(Hash dictHash);
```

## Parameters
* **dictHash**:

## Return value

## Research
```json
{
 "rva": "0x03CD3C60",
 "calls": 239,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Walks the camera data dict list, entry +0x40 == hash and state +0x10 == 3 (loaded); scripts: if !this(\"default_hint_cam\") && !_IS_CAMERA_DATA_DICT_LOADING(..) then _LOAD_CAMERA_DATA_DICT; sorts just before _IS_CAMERA_DATA_DICT_LOADING [RDR2 same native: _IS_CAM_DATA_DICT_LOADED] [RDR2 same native: _IS_CAM_DATA_DICT_LOA"
}
```
