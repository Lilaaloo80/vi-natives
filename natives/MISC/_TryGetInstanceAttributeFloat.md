---
ns: MISC
aliases: ["TRY_GET_PLAYER_DATA_FLOAT"]
confidence: rage.tools estimate low
---
## _TRY_GET_INSTANCE_ATTRIBUTE_FLOAT

```c
// 0x2082B2A2816D154D
BOOL _TRY_GET_INSTANCE_ATTRIBUTE_FLOAT(int p0, int p1, Hash p2, Any* p3);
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
 "rva": "0x045096B0",
 "calls": 1,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "LOW: *0x149e25720+0x180 store, table +0x38 by attribute then key (loc<<32|idx), 4-byte value; Method_10. Same table offsets as _TRY_GET_LOCATION_ATTRIBUTE_FLOAT; key = sublocation index of a location, noun kept in rva order"
}
```
