---
ns: STREAMING
aliases: ["_UPDATE_SCRIPTED_SPOT_LIGHT"]
confidence: rage.tools r1-high
---
## _UPDATE_SCRIPTED_PREFETCH_FRUSTUM

```c
// 0xA199544B1C8095C8
void _UPDATE_SCRIPTED_PREFETCH_FRUSTUM(Any lightHandle, Vector3 position, Vector3 direction, float p3, float p4, float p5);
```

## Parameters
* **lightHandle**:
* **position**:
* **direction**:
* **p3**:
* **p4**:
* **p5**:

## Research
```json
{
 "rva": "0x03C18380",
 "calls": 20,
 "arg_cells": 8,
 "return_cells": 0,
 "evidence": "Not a light: copies the 0x730-byte camera frame like _ADD_PREFETCH_FRUSTUM_TIMED, sets pos/dir basis and fov/near/far, re-registers via its helper; handle from _ADD_PREFETCH_FRUSTUM. Keeps PREFETCH_FRUSTUM noun; SCRIPTED keeps UpdateRender<x<UpdateVisual."
}
```
