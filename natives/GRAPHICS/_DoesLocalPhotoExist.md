---
ns: GRAPHICS
confidence: rage.tools iter2-medium
---
## _DOES_LOCAL_PHOTO_EXIST

```c
// 0xE93AD17DEBD1246F
BOOL _DOES_LOCAL_PHOTO_EXIST(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C077B0",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "(id)->bool: id>0 searched linearly in the local photo list 0x1478cce70 (shared with _STATUS_OF_DELETE_LOCAL_PHOTO); shared.cs drops cached ids that fail it. Window DOES_ENTITY_HAVE_PHYSICS..DOES_PARTICLE_FX_LOOPED_EXIST."
}
```
