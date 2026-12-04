---
ns: MISC
aliases: ["_RELEASE_REQUEST_HANDLE"]
confidence: rage.tools iter2-medium
---
## _RELEASE_OUTFIT_REQUEST

```c
// 0x73D9CF64D8561193
void _RELEASE_OUTFIT_REQUEST(Any* p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03E8EEA0",
 "calls": 25,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Same request map 0x147895a28/lock as _HAS_OUTFIT_REQUEST_LOADED: finds the handle and releases by type flags (+10 bits 2/4/8). Scripts call it on cancel when handle[0]!=0, with _REQUEST_OUTFIT_FROM_PED. Sorts after _RELEASE_OUTFIT_COLLECTION."
}
```
