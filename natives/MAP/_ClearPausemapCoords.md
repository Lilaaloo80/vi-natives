---
ns: MAP
confidence: rage.tools iter1-high
---
## _CLEAR_PAUSEMAP_COORDS

```c
// 0xBFD357D58360B320
void _CLEAR_PAUSEMAP_COORDS();
```

## Research
```json
{
 "rva": "0x044BD350",
 "calls": 5,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "0x044BD350->0x044f7720: exact RDR3 MAP::_CLEAR_PAUSEMAP_COORDS match; writes (10000.0f,-1.0f,0) via SharedBy2_ClearPausemapCoords (inverse of _SET_PAUSEMAP_COORDS_WITH_RADIUS at 0x044C3850). True C++ window is ClearLookAt..ClearPed* (both anchors are C++ bumps)."
}
```
