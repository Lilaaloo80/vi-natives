---
ns: MISC
aliases: ["_FIND_ALL_SCRIPT_AREAS_OF_TYPE"]
confidence: rage.tools iter2-medium
---
## _FIND_ALL_SCRIPT_AREAS_WITH_SPAWN_POINTS

```c
// 0xDF64CD687F057374
int _FIND_ALL_SCRIPT_AREAS_WITH_SPAWN_POINTS(Any* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C18E50",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Walks registry kind 0x93 (the spawn-point extension _GET_SCRIPT_AREA_NUM_SPAWN_POINTS/_GET_SCRIPT_AREA_SPAWN_POINT read), copies area ids into a new script array, returns the count; callers loop the ids into _GET_SCRIPT_AREA_SPAWN_POINT"
}
```
