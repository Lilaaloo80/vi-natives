---
ns: LAW
confidence: rage.tools iter2-medium
---
## _GET_COP_POPULATION_SET_FOR_JURISDICTION

```c
// 0x285428D440A82814
Hash _GET_COP_POPULATION_SET_FOR_JURISDICTION(int p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03E84F40",
 "calls": 20,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Looks up the jurisdiction area, its extension type 0x67, and maps the hash through its sorted remap table, else returns the input. Scripts pass _GET_JURISDICTION_OF_PED/_AT_COORDS then feed RESERVE_AMBIENT_PEDS or _PICK_VEHICLE_MODEL_FROM_POPULATION_SET."
}
```
