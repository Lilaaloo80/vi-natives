---
ns: POPULATION
confidence: rage.tools iter2-medium
---
## _POPULATION_PLACE_PERSCHAR_AT_COORDS_FACING

```c
// 0xBAC8226ED3D4F272
BOOL _POPULATION_PLACE_PERSCHAR_AT_COORDS_FACING(Any* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BD3810",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "struct {target pos, facing ref pos} -> 142865520 on placement manager 14a4b9c50: nearest point for target (slot 1) and ref (slot 0), sets +0x2b3; story000 passes target and player coords; twin of 0x37CC (sorts before it)"
}
```
