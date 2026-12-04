---
ns: MISC
aliases: ["_QUERY_SCRIPT_AREA_AT_COORDS"]
confidence: rage.tools iter2-medium
---
## _READ_NEAREST_SCRIPT_AREA_OF_TYPE

```c
// 0x10117A64433BD4FA
BOOL _READ_NEAREST_SCRIPT_AREA_OF_TYPE(Vector3 p0, int p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04504890",
 "calls": 22,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "type<10: area query at coords, nearest area whose extension 0x91 +0x20 == type; writes {id,name hash,0,type} via 1413be3e0 shared with _GET_CURRENT_PLAYER_SCRIPT_AREA_OF_TYPE. QUERY sorts before _QUEUE_*, so READ: _QUEUE_PED_*<x<_REENABLE_*."
}
```
