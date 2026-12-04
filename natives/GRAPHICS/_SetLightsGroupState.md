---
ns: GRAPHICS
confidence: rage.tools iter2-medium
---
## _SET_LIGHTS_GROUP_STATE

```c
// 0xD8D86CF6ABAE9BD1
void _SET_LIGHTS_GROUP_STATE(Hash p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C15570",
 "calls": 286,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Validates key in map 1475289b8/c0 and posts message 0x262 (key,state). Exec window _SET_LIGHTS_COLOR_FOR_ENTITY<x<_SET_LIGHTS_INTENSITY_FOR_ENTITY forces SetLights*; mkultradrugtrip toggles state pairs like a light switch. 286 calls."
}
```
