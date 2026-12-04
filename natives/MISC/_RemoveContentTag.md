---
ns: MISC
aliases: ["REMOVE_NAVMESH_BLOCKING_AREA", "_REMOVE_HASHED_SUB_REQUEST"]
confidence: rage.tools iter2-medium
---
## _REMOVE_CONTENT_TAG

```c
// 0xE9B709953296CC38
void _REMOVE_CONTENT_TAG(Hash p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03CD5DA0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "143cdf440 finds the id in Swiss map 0x149e40d80 (the map _ADD_CONTENT_TAG inserts (id, tag, bool) into), releases the (id,tag) object (145758600/640) and erases the tag sub-entry. Only a native.cs wrapper calls it."
}
```
