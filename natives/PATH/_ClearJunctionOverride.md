---
ns: PATH
aliases: ["_CLEAR_ROUTE_REQUEST", "_CLEAR_JUNCTION_ENTRANCE_PRIORITY"]
confidence: rage.tools iter2-medium
---
## _CLEAR_JUNCTION_OVERRIDE

```c
// 0xC49EC99CF953A24B
void _CLEAR_JUNCTION_OVERRIDE(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x0445CE90",
 "calls": 27,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Junction record by id: zeroes the timed light override block +0xc30 (mode bytes), +0xc34 (phase mask), +0xc38 (duration) that C8F7/2570/921B/3768 set; scripts call it in cleanup with ids from _GET_JUNCTION_ID_CLOSEST_TO_COORDS"
}
```
