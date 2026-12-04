---
ns: MISC
aliases: ["_TRY_GET_LOCATION_LINKED_AT_INDEX"]
confidence: rage.tools iter2-medium
---
## _TRY_GET_LOCATION_LINK_TO_AT_INDEX

```c
// 0x65C66DBA6C3C6A4B
BOOL _TRY_GET_LOCATION_LINK_TO_AT_INDEX(int p0, Hash p1, int p2, Any* p3);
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
 "rva": "0x04509D70",
 "calls": 2,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "Twin of 0x45E7 on the second link array (record +0x10); shared bounds index by _GET_NUM_LOCATION_LINKS_TO(id,type) and passes out to _TRY_GET_LOCATION_TEMPLATE. FROM < TO keeps executable order."
}
```
