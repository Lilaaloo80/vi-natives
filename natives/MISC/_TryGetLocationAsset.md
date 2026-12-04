---
ns: MISC
aliases: ["_TRY_GET_POI_BUILDING", "_TRY_GET_LOCATION_BUILDING"]
confidence: rage.tools estimate low
---
## _TRY_GET_LOCATION_ASSET

```c
// 0x69BA2F8A74D8585D
BOOL _TRY_GET_LOCATION_ASSET(int p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03E92AE0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: looks the 64-bit key up in map 0x1498f81f0 (the one 677D enumerates) and copies the 0x40-byte record (key, GUID, ints, flags +0x38) out; shared.cs reads f_38&4 for a registered entity. Sorts LOCATION_AREA_TAGS<x<LOCATION_COORDS."
}
```
