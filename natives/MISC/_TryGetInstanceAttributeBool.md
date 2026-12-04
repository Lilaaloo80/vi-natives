---
ns: MISC
aliases: ["TRY_GET_PLAYER_DATA_ENUM"]
confidence: rage.tools estimate low
---
## _TRY_GET_INSTANCE_ATTRIBUTE_BOOL

```c
// 0x6A6B0A7AC35D2D29
BOOL _TRY_GET_INSTANCE_ATTRIBUTE_BOOL(int p0, int p1, Hash p2, Any* p3);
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
 "rva": "0x04509650",
 "calls": 1,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "LOW: *0x149e25720+0x180 store, table +0x50 by attribute then key (loc<<32|idx), byte value; Method_9. Same table offsets as _TRY_GET_LOCATION_ATTRIBUTE_BOOL; key = sublocation index of a location, noun kept in rva order"
}
```
