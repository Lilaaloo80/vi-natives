---
ns: MISC
confidence: rage.tools estimate low
---
## _DOOR_SYSTEM_IS_LOCATION_OF_TYPE

```c
// 0xF14DCB878CEA7BD8
BOOL _DOOR_SYSTEM_IS_LOCATION_OF_TYPE(int p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03CD0310",
 "calls": 4,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: content location (142f04fe0, table 149e25070) -> *(rec+8) int list +0x14/+0x18 scanned for the hash; scripts test 0x63723981/0xB5A39DD3 before anchor coords. Window DOOR_SYSTEM_GET_IS_PHYSICS_LOADED<x<_EMPTY_COMBAT_GROUP forces the odd prefix."
}
```
