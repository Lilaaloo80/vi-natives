---
ns: MISC
aliases: ["_UNLOCK_POI_FOR_CHARACTER"]
confidence: rage.tools iter2-medium
---
## _TRY_REMOVE_LOCATION_STATUS

```c
// 0x05A39E4AC2EB3F37
BOOL _TRY_REMOVE_LOCATION_STATUS(Hash p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03E92E70",
 "calls": 19,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Erases entries of map 0x1498F8030 (which _TRY_ADD_LOCATION_STATUS fills): all of the location's when status is 0, else the hashed (id,status) key, then notifies; scripts pass 0 for locations released at cleanup."
}
```
