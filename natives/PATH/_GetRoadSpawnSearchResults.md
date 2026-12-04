---
ns: PATH
aliases: ["_GET_SAFE_NODE_SEARCH_RESULTS", "_GET_SAFE_SPAWN_SEARCH_RESULTS"]
confidence: rage.tools iter2-medium
---
## _GET_ROAD_SPAWN_SEARCH_RESULTS

```c
// 0xC4E5FA0D5FF2E6A0
BOOL _GET_ROAD_SPAWN_SEARCH_RESULTS(int p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x0445ECC0",
 "calls": 28,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Copies the request's 0x50-stride results (+0x130, count +0x12c) into a script array: position f_0, direction f_10 (heading via GET_HEADING_FROM_VECTOR_2D), score f_30; scripts place vehicles at them. Sorts _GET_ROAD_NODE_SPEED_LIMIT < x < _GET_SCENARIO_*."
}
```
