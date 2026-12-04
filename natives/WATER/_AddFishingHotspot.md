---
ns: WATER
aliases: ["_ADD_AMBIENT_DISTURBANCE_AREA"]
confidence: rage.tools iter2-high
---
## _ADD_FISHING_HOTSPOT

```c
// 0x0DFE90FD03F21411
int _ADD_FISHING_HOTSPOT(int p0, Vector3 p1, Any p2, Any p3, Any p4, Any p5);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:
* **p5**:

## Return value

## Research
```json
{
 "rva": "0x04A7E310",
 "calls": 1,
 "arg_cells": 7,
 "return_cells": 1,
 "evidence": "Copies a 7-cell struct (type, prop position, 1.0/6.0 radii), gives it a new id and appends to the 0x80-byte array at 0x14a4dc030/038 that WATER::_REMOVE_FISHING_HOTSPOT and _RESET_FISHING_HOTSPOTS use; only hightechfishing calls it."
}
```
