---
ns: STREAMING
aliases: ["_IS_SCRIPTED_SPOT_LIGHT_VALID"]
confidence: rage.tools estimate low
---
## _IS_PREFETCH_FRUSTUM_VALID

```c
// 0x17DD3CABB194332B
BOOL _IS_PREFETCH_FRUSTUM_VALID(Any p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C0EE90",
 "calls": 7,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: 141ab1580 finds the handle in the pool _ADD_PREFETCH_FRUSTUM fills (records with 0x730-byte camera frame, +0xc10/+0xc18), != 0. Scripts recreate the frustum when false. Not a spot light. Window IS_MAP_ENTITY_PINNED..IS_SHOCKING_EVENT."
}
```
