---
ns: POPULATION
confidence: rage.tools iter2-medium
---
## _POPULATION_PLACE_PERSCHAR_AT_COORDS

```c
// 0x37CC393D1535153C
BOOL _POPULATION_PLACE_PERSCHAR_AT_COORDS(Vector3 p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BD3870",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "same core 142865520(pos, zero ref) as 0xBAC8 without the facing position; story000 calls it in the branch without a reference; sorts after the _FACING form in the placed-perschar block"
}
```
