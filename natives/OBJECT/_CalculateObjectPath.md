---
ns: OBJECT
aliases: ["_CACHE_ENTITY_HASH_LIST", "_CALL_OBJECT_ACTION_WITH_PARAMS"]
confidence: rage.tools estimate low
---
## _CALCULATE_OBJECT_PATH

```c
// 0x1DAF9AF03C1C9880
void _CALCULATE_OBJECT_PATH(Object p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A7F410",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: (object,&data): data struct is the _SET_SPORTS_PED_DATA layout (hash +0xC, coords +0x28); builds launch dir/angle from object matrix and steps it into object path comp 0x1a that _COMPUTE_OBJECT_PATH_POINT samples right after"
}
```
