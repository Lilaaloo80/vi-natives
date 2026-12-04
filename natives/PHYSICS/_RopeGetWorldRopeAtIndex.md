---
ns: PHYSICS
aliases: ["TARGET_POINT_FROM_INDEX"]
confidence: rage.tools iter2-medium
---
## _ROPE_GET_WORLD_ROPE_AT_INDEX

```c
// 0xE17F9516415B48A3
Entity _ROPE_GET_WORLD_ROPE_AT_INDEX(int p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04461830",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 2,
 "evidence": "Same body as 0xF045 (142e7cd60, live rope +0x28 == -1, object handle out) but on the global rope manager *14ab6c900, the world twin; sits between _ROPE_GET_ENTITY_ROPES and _ROPE_GET_WORLD_ROPES"
}
```
