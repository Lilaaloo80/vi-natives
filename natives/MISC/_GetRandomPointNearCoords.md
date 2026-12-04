---
ns: MISC
aliases: ["_GET_RANDOM_SPAWN_POINT_NEAR_COORDS"]
confidence: rage.tools estimate low
---
## _GET_RANDOM_POINT_NEAR_COORDS

```c
// 0xFCFD91BD6D03E398
BOOL _GET_RANDOM_POINT_NEAR_COORDS(Vector3 p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03C1AFB0",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: spatial query around coords (type 0x200, filter cb 143c1be30, max 32 hits), picks one with the RNG and copies its 20 bytes to out+8; story000 reads out.f_8 as a position. Order GET_PED_CRIMES_OF_TYPE<x<HAS_PED_...; what is hit unknown."
}
```
