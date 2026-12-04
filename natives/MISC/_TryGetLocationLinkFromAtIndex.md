---
ns: MISC
aliases: ["_TRY_GET_LOCATION_LINK_AT_INDEX"]
confidence: rage.tools iter2-medium
---
## _TRY_GET_LOCATION_LINK_FROM_AT_INDEX

```c
// 0x45E7400267E0181B
BOOL _TRY_GET_LOCATION_LINK_FROM_AT_INDEX(int p0, Hash p1, int p2, Any* p3);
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
 "rva": "0x04509D10",
 "calls": 2,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "Location map *0x149e25720, link record (id,type) first array {+4 count,+8 data}; out = data[index]. Shared bounds index by _GET_NUM_LOCATION_LINKS_FROM(id,type) and feeds out to _TRY_GET_LOCATION_TEMPLATE."
}
```
