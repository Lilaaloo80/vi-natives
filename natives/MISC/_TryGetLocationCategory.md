---
ns: MISC
confidence: rage.tools iter2-medium
---
## _TRY_GET_LOCATION_CATEGORY

```c
// 0x382E44B1F99F91B5
BOOL _TRY_GET_LOCATION_CATEGORY(int p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04509BF0",
 "calls": 5,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Map 0 of location table 149e24e78 (0x38 entries): out = byte +0x18; scripts switch on 1..30 (12, 15, 17, 18/19) and fall back to the map-1 twin 0xCD92, then store category. Sorts ATTRIBUTE_VECTOR<x<DISPLAY_INFO."
}
```
