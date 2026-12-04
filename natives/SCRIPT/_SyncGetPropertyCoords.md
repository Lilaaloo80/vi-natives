---
ns: SCRIPT
aliases: ["_SYNC_GET_POSITION_BY_HASH", "_SYNC_GET_INFO_BY_HASH"]
confidence: rage.tools iter2-medium
---
## _SYNC_GET_PROPERTY_COORDS

```c
// 0x0BBFCA70F8D303A0
BOOL _SYNC_GET_PROPERTY_COORDS(Hash p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04465740",
 "calls": 92,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Estate/property definition lookup (1414d9d20) copies three floats to the out vector, returns found; 92 sites store it beside _GET_PROPERTY_INFO for the same hash. SYNC prefix forced by window _SYNC_GET_DATA_LIST < x < _SYNC_GET_REGISTERED."
}
```
