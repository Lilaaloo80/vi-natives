---
ns: MAP
aliases: ["_SET_PAUSEMAP_DISABLED"]
confidence: rage.tools estimate low
---
## _SET_PAUSEMAP_ZONE_OVERRIDE_ACTIVE

```c
// 0x93987664031AED3F
void _SET_PAUSEMAP_ZONE_OVERRIDE_ACTIVE(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044C38B0",
 "calls": 12,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: minimap manager (as _RESET_MAP_ZOOM, _SET_SHOW_MINIMAP_OVERRIDE +0x488) byte +0x486 = bool; 1 with _SET_CURRENT_MAP_ZONE(void) for the jet interior and in introprologue, 0 on reset. Reader not traced. _SET_PAUSEMAP_COORDS.. < x"
}
```
