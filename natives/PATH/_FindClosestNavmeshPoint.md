---
ns: PATH
confidence: rage.tools iter2-medium
---
## _FIND_CLOSEST_NAVMESH_POINT

```c
// 0x46B2A15AF2D22DCF
Vector3 _FIND_CLOSEST_NAVMESH_POINT(Vector3 p0, float p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04BC9D40",
 "calls": 7,
 "arg_cells": 4,
 "return_cells": 2,
 "evidence": "Path server DAT_14ab7f678: finds a navmesh poly within radius of coords (14150d210, flag bits 1/2 toggle the query mask) and returns the closest point on it (14522b9d0), else zero vector; scripts pass (pos,5/100,3) and test for zero."
}
```
