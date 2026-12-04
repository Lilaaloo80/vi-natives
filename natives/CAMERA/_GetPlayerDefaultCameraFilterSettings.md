---
ns: CAMERA
aliases: ["_GET_PLAYER_DEFAULT_CAMERA_DATA"]
confidence: rage.tools estimate low
---
## _GET_PLAYER_DEFAULT_CAMERA_FILTER_SETTINGS

```c
// 0x27CA06ED6F004954
BOOL _GET_PLAYER_DEFAULT_CAMERA_FILTER_SETTINGS(Any* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04500BB0",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: copies the 8-float block (+0x390, blended to +0x3b0 by +0x414) of camera object 0x1498c14c8 to out, returns bit +0x435&8; photo-mode code edits the 0..1 sliders and writes them back via 0xE7F3. Sibling of _GET_PLAYER_DEFAULT_CAMERA_LENS_SETTINGS"
}
```
