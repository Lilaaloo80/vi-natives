---
ns: MISC
aliases: ["_TRY_SET_POI_MAP_FOCUS"]
confidence: rage.tools iter2-medium
---
## _TRY_SET_ACTIVE_LOCATION_SET

```c
// 0x34F5EF7DD059B814
BOOL _TRY_SET_ACTIVE_LOCATION_SET(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E92ED0",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Looks the hash up in map 0x1498F8110 (0x58-byte entries) and on success stores it as the active set 0x1498F80B8 that _TRY_GET_LOCATION_* and _GET_SET_LOCATION_HASHES read; scripts pass literal hashes before _TRY_ADD_LOCATION_STATUS."
}
```
