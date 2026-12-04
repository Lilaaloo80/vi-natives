---
ns: PATH
aliases: ["_IS_SAFE_NODE_SEARCH_READY", "_IS_ROAD_NODE_SEARCH_COMPLETE"]
confidence: rage.tools iter2-medium
---
## _IS_ROAD_SPAWN_SEARCH_COMPLETE

```c
// 0xC64DAA4BCC4151FA
BOOL _IS_ROAD_SPAWN_SEARCH_COMPLETE(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x0445FFE0",
 "calls": 28,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "True when the request id is gone or its state +0x100 == 2; scripts poll it on the id from 0x4194 before 0xC4E5. Soft neighbours _IS_ROAD_NODE_REGION_LOADED < x < _IS_ROUTE_BLOCKED_BY_ENTITY force an IsRoa.. noun; 'spawn' part inferred."
}
```
