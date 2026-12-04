---
ns: MISC
confidence: rage.tools iter2-medium
---
## _TRY_GET_LOCATION_FLAGS

```c
// 0x4DE9EE52F9F0508C
BOOL _TRY_GET_LOCATION_FLAGS(int p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04509CB0",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Map 0 of 149e24e78: copies bits 0-5 of entry byte +0x19 into *out; gamemodes tests &1 / &4 and falls back to the map-1 twin 0x0272. Sorts DISPLAY_INFO<x<LINK_AT_INDEX."
}
```
