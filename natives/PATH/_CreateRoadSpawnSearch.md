---
ns: PATH
aliases: ["_CREATE_SAFE_NODE_SEARCH", "_CREATE_SAFE_POSITION_SEARCH"]
confidence: rage.tools iter2-medium
---
## _CREATE_ROAD_SPAWN_SEARCH

```c
// 0x4194D89441A3EFEF
int _CREATE_ROAD_SPAWN_SEARCH(Any* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x0445CFD0",
 "calls": 31,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "1415a8d30 copies a script struct (centre, radius 25-350, heading range clamped to 180 deg, include/exclude flag sets, volumes) into an async request, returns its id. Centre often a vehicle node. Sorts _COMPLETE_POI_VISIT < x < _CREATE_SCENARIO_*."
}
```
