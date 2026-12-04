---
ns: MISC
aliases: ["TUNABLE_TRY_GET_FLOAT", "_TRY_GET_LOCATION_TAG_STRING"]
confidence: rage.tools estimate low
---
## _TRY_GET_LOCATION_TAG_TARGET

```c
// 0xA04DB08D465E063D
BOOL _TRY_GET_LOCATION_TAG_TARGET(int p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04509EF0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: same 40-byte flow_routes record by id, copies 8 bytes {locationId, variant or -1}; shared resolves the id through the location template when -1, else walks 0xAFEF lists. Not a string."
}
```
