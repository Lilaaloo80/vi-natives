---
ns: GRAPHICS
aliases: ["_ADD_POSTFX_VOLUME", "_SET_VOLUMETRIC_POSTFX_PARAMS"]
confidence: rage.tools iter2-medium
---
## _SET_VOLUME_RENDER_SETTINGS

```c
// 0x992FCF3F04AF2EBD
void _SET_VOLUME_RENDER_SETTINGS(int p0, int p1, Vector3 p2, Vector3 p3, Vector3 p4, float p5, float p6, float p7, BOOL p8);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:
* **p5**:
* **p6**:
* **p7**:
* **p8**:

## Research
```json
{
 "rva": "0x03C16A10",
 "calls": 1,
 "arg_cells": 12,
 "return_cells": 0,
 "evidence": "type 1..6: 1425d4260 then 1425d45f0 store an entry keyed by volume id in render settings 149aae570, the list _RESET_RENDER_SETTINGS_FOR_VOLUME empties; then _SET_ANIMPOSTFX_ATTACH_VOLUME(hash,2,id). Window bars SET_RENDER_*, so noun reordered."
}
```
