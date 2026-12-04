---
ns: ENTITY
aliases: ["_SET_ENTITY_LOCKON_POINT_OFFSET", "_SET_LOCKON_OFFSET_FOR_ENTITY"]
confidence: rage.tools exe-ghidra-medium
---
## _SET_LOCKON_POINT_OFFSET_FOR_ENTITY

```c
// 0x46014ACA5080CF66
void _SET_LOCKON_POINT_OFFSET_FOR_ENTITY(Entity p0, Vector3 offset);
```

## Parameters
* **p0**:
* **offset**:

## Research
```json
{
 "rva": "0x03C15740",
 "calls": 4,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "ped/vehicle/object only; gets or adds targetting component 0x3b (shared with _SET_ENTITY_TARGETTABLE) and stores the vector at +0x60; scripts pass (0,-0.05,0) after _SET_ENTITY_TARGETTABLE; modpapi dump names it LOCKON_POINT_OFFSET [RDR2 same native: _SET_ENTITY_LOCKON_POINT_OFFSET] [RDR2 same native: _SET_ENTITY_LOCKO"
}
```
