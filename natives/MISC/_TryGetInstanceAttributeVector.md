---
ns: MISC
aliases: ["TUNABLE_GET_ARRAY_INT"]
confidence: rage.tools estimate low
---
## _TRY_GET_INSTANCE_ATTRIBUTE_VECTOR

```c
// 0x7C8D371B53AD0347
BOOL _TRY_GET_INSTANCE_ATTRIBUTE_VECTOR(int p0, int p1, Hash p2, Any* p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Return value

## Research
```json
{
 "rva": "0x04509830",
 "calls": 1,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "LOW: *0x149e25720+0x180 store, table +0x68 by attribute then key (loc<<32|idx), 2-cell value; Method_11, 2-cell default. Same table offsets as _TRY_GET_LOCATION_ATTRIBUTE_VECTOR; key = sublocation index of a location, noun kept in rva order"
}
```
