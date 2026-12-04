---
ns: PHYSICS
aliases: ["_ROPE_GET_ENTITY_ROPE"]
confidence: rage.tools iter2-medium
---
## _ROPE_GET_ENTITY_ROPE_AT_INDEX

```c
// 0xF0458EDECC7DE566
Entity _ROPE_GET_ENTITY_ROPE_AT_INDEX(Entity p0, int p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04461740",
 "calls": 1,
 "arg_cells": 4,
 "return_cells": 2,
 "evidence": "entity rope manager 144480080(entity,0) as _ROPE_GET_ENTITY_ROPES; 142e7cd60(mgr,a,b) picks one live rope (+0x28 == -1) and returns its object handle; script null-checks it. Sorts between _ROPE_ENABLE_WORLD_ROPE and _ROPE_GET_ENTITY_ROPES"
}
```
