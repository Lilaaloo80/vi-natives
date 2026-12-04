---
ns: PHYSICS
aliases: ["_IS_ROUTE_BLOCKED_BY_ENTITY"]
confidence: rage.tools iter2-medium
---
## _IS_ROPE_INTERSECTING_SEGMENT

```c
// 0x3F58ACB10483A19D
BOOL _IS_ROPE_INTERSECTING_SEGMENT(Entity p0, Vector3 p1, Vector3 p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04460040",
 "calls": 3,
 "arg_cells": 6,
 "return_cells": 1,
 "evidence": "Resolves a rope (SharedBy11, the _ROPE_* resolver; shared.cs passes _ROPE_CREATE's handle), box-tests start-end against its bounds (+0.03), then segment-vs-segment over its nodes (+0x18 stride 0x50). IsRoadNodeSearchComplete < x < IsSaveInProgress."
}
```
