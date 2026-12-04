---
ns: CAMERA
confidence: rage.tools iter1-medium
---
## _HAS_CAM_SCRIPT_RESOURCE

```c
// 0x5D51AD41BD033BA8
BOOL _HAS_CAM_SCRIPT_RESOURCE(Cam p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CD36C0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "0x03CD36C0->143ce1770 searches script handlers in 0x14aad5eb0 via FUN_141f67db0(0x14aad5eb0,0x12,cam,0) for resource type 0x12. Called in mistermangrovehelicopterhunt.cs:2051 after SET_CAM_ACTIVE(cam,false) to gate RENDER_SCRIPT_CAMS/DESTROY_CAM; before _HAS_CONTENT_LOADED."
}
```
