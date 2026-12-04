---
ns: ENTITY
confidence: rage.tools iter1-medium
---
## _GET_ARE_ANY_ENTITY_LIGHTS_ON

```c
// 0x80A59E1951907606
BOOL _GET_ARE_ANY_ENTITY_LIGHTS_ON(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C08C20",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "0x03C08C20->0x141533080 checks entity light/drawable comp 0x145162130 list +0x3c/+0x40 for any entry with +0x10d bit 0 set (1 if absent); shared.cs:749444 gates on it after _GET_RENDERTARGET_NUM_OF_MODEL. Not GET_ANIM_DURATION; fits GetAll..GetAvailable micro-window."
}
```
