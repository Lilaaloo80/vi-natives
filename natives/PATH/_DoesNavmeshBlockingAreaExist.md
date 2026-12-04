---
ns: PATH
aliases: ["DOES_LATEST_BRIEF_STRING_EXIST", "_DOES_KNOWN_AREA_HAVE_FLAG", "_DOES_NAMED_AREA_HAVE_FLAG_SET"]
confidence: rage.tools iter2-medium
---
## _DOES_NAVMESH_BLOCKING_AREA_EXIST

```c
// 0x9A14672A29C1B934
BOOL _DOES_NAVMESH_BLOCKING_AREA_EXIST(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BC97E0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Script area by id (0x14ab5d230), returns bit 0x10 of +0x61, the bit _REMOVE_NAVMESH_BLOCKING_AREA requires; script calls REMOVE on the same _TAG_GET_AREA only when true. Span-1 window DOES_GROUP_EXIST<x<DOES_NAVMESH_BLOCKING_OBJECT_EXIST."
}
```
