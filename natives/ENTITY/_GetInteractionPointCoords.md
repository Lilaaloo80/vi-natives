---
ns: ENTITY
confidence: rage.tools iter2-medium
---
## _GET_INTERACTION_POINT_COORDS

```c
// 0x29903C7A0C637A32
BOOL _GET_INTERACTION_POINT_COORDS(Entity p0, Hash p1, Any* p2, Any* p3, Any* p4);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:

## Return value

## Research
```json
{
 "rva": "0x03C0AF60",
 "calls": 5,
 "arg_cells": 6,
 "return_cells": 1,
 "evidence": "Same archetype point table as _GET_INTERACTION_POINT_TRANSFORM: point type!=8/9 writes vec +0x40 and NaN second vec, else computes both (14003a520), bool=type 8/9. shared.cs calls it right after TRANSFORM. Sorts before it."
}
```
