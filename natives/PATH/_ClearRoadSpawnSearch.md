---
ns: PATH
aliases: ["_CLEAR_SAFE_NODE_SEARCH", "_CLEAR_SAFE_POSITION_SEARCH"]
confidence: rage.tools iter2-medium
---
## _CLEAR_ROAD_SPAWN_SEARCH

```c
// 0xBF7F799A6B0EEE29
void _CLEAR_ROAD_SPAWN_SEARCH(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x0445CEE0",
 "calls": 61,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Under lock 14a031590 finds the async request by id (141549da0, map 14a02e358) and frees it; scripts release after reading results. Sorts _CLEAR_JUNCTION_ENTRANCE_PRIORITY < x < COLLECTABLE_*. Road-spawn noun shared with 4194/C64D/C4E5."
}
```
