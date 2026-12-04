---
ns: OBJECT
aliases: ["_FORCE_OBJECT_SKELETON", "_FORCE_OBJECT_PHYSICS_INSTANCE"]
confidence: rage.tools iter1-medium
---
## _OBJECT_FORCE_PHYSICS_INSTANCE

```c
// 0x0BEF5D03B6EBC651
BOOL _OBJECT_FORCE_PHYSICS_INSTANCE(Object p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04C15FC0",
 "calls": 18,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "0x04C15FC0->0x145e90780 resolves Object, creates physics instance via 0x1406e2d90(obj,0) if 0x144e258a0==0, returns bool; follows C++ Object*-prefixed neighbors 0x04C15F00 (ObjectBreakAllFragmentBones) & 0x04C15F60 (ObjectFixFragment); renamed to fix window violation."
}
```
