---
ns: POPULATION
confidence: rage.tools iter2-medium
---
## _POPULATION_GET_PLACED_PERSCHAR_COORDS

```c
// 0xD067A1AF27B1112F
Vector3 _POPULATION_GET_PLACED_PERSCHAR_COORDS(Any* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BD3660",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 2,
 "evidence": "Slot 0 (+0x298) of DAT_14a4b9c50: takes point +0x194 of its point array (stride 0xF0) and the entity matrix to compute a position (navmesh query as 0x46B2); zeroes out int; story000 fallback after 0x09A6."
}
```
