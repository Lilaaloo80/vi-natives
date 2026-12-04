---
ns: PHYSICS
confidence: rage.tools iter2-medium
---
## _ROPE_GET_WORLD_ROPES

```c
// 0xDD43AF1BE485C025
BOOL _ROPE_GET_WORLD_ROPES(Hash p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x044618A0",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "14447fc10 on global rope manager *14ab6c900: counts live ropes of the hash group, sizes a script array and fills it with their object handles (same helpers as _ROPE_GET_ENTITY_ROPES); kolt stash house caches arrays for 0xF2FBC554"
}
```
