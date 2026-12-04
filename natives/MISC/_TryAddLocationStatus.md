---
ns: MISC
aliases: ["_TRY_ADD_POI"]
confidence: rage.tools iter2-medium
---
## _TRY_ADD_LOCATION_STATUS

```c
// 0x3F78690E9BF05522
BOOL _TRY_ADD_LOCATION_STATUS(Any* p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03E929C0",
 "calls": 12,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Validates the (location id, entity) key via location set 0x1498F80A8 and inserts (id, status hash) into map 0x1498F8030, returning success; _TRY_REMOVE_LOCATION_STATUS erases from that map. Scripts pass 0xA581DCEC after _TRY_SET_ACTIVE_LOCATION_SET."
}
```
