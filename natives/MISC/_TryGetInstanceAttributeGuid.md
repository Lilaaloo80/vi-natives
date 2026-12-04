---
ns: MISC
aliases: ["TRY_GET_PLAYER_DATA_HASH"]
confidence: rage.tools estimate low
---
## _TRY_GET_INSTANCE_ATTRIBUTE_GUID

```c
// 0xD4A05A2A942363DA
BOOL _TRY_GET_INSTANCE_ATTRIBUTE_GUID(int p0, int p1, Hash p2, Any* p3);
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
 "rva": "0x04509710",
 "calls": 1,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "LOW: *0x149e25720+0x180 store, table +0x80 by attribute then key (loc<<32|idx), 16-byte value; Method_12, Guid.Empty default. Same table offsets as _TRY_GET_LOCATION_ATTRIBUTE_GUID; key = sublocation index of a location, noun kept in rva order"
}
```
