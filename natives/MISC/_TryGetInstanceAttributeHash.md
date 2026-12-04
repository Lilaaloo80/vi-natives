---
ns: MISC
aliases: ["TRY_GET_PLAYER_DATA_INT"]
confidence: rage.tools estimate low
---
## _TRY_GET_INSTANCE_ATTRIBUTE_HASH

```c
// 0xBECF73D91A46571D
BOOL _TRY_GET_INSTANCE_ATTRIBUTE_HASH(int p0, int p1, Hash p2, Any* p3);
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
 "rva": "0x04509770",
 "calls": 1,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "LOW: *0x149e25720+0x180 store, table +0x20 by attribute then key (loc<<32|idx), 4-byte value; Method_6, (uint) default. Same table offsets as _TRY_GET_LOCATION_ATTRIBUTE_HASH; key = sublocation index of a location, noun kept in rva order"
}
```
