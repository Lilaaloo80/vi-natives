---
ns: MISC
aliases: ["_IS_ESTATE_AREA_MODEL", "_IS_ENTITY_MODEL_IN_MODEL_SET"]
confidence: rage.tools estimate low
---
## _IS_ESTATE_ENTRY_ENTITY_MODEL

```c
// 0x525936EE924FE9ED
BOOL _IS_ESTATE_ENTRY_ENTITY_MODEL(Hash p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x0445F890",
 "calls": 8,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: 14447b030 (shared with DBE3) walks the group's members and matches model +0x1d8 or the 0x30-stride alternates; bool only. Scripts pass 0xC04F09DE + GET_ENTITY_MODEL then request 'exit'; sorts IS_AUTO_SAVE_PENDING..IS_LARGE_VEHICLE"
}
```
