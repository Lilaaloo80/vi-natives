---
ns: MISC
confidence: rage.tools estimate low
---
## _DESTROY_OBJECTS_IN_VOLUME

```c
// 0x7E91805A03AEDDFF
void _DESTROY_OBJECTS_IN_VOLUME(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03E83B50",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: gets the volume (type 0x2a72c62b), its bounds via vfunc +0x60, runs the entity iterator over the bounds with callback 0x143eb6410 on pool 0x14aad4060 objects; story000 calls it after _CLEAR_VOLUME_AREA_WITH_FLAGS. Callback effect not traced."
}
```
