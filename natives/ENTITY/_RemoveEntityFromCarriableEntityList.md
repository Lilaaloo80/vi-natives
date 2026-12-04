---
ns: ENTITY
aliases: ["_REMOVE_ENTITY_FROM_ENTITY_IGNORE_LIST"]
confidence: rage.tools iter1-medium
---
## _REMOVE_ENTITY_FROM_CARRIABLE_ENTITY_LIST

```c
// 0x59133F0C1378BF4F
void _REMOVE_ENTITY_FROM_CARRIABLE_ENTITY_LIST(Entity p0, Entity p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03C10EF0",
 "calls": 3,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "0x03C10EF0->0x03C29B60: gets comp 0x140548400 (shared with _IS_ENTITY_TIED_DOWN) on parent, removes carriableEntity from 0x90-stride list (+0x14/+0x18), marks dirty & posts event; robberbankjob loops _GET_CARRIABLE_ENTITY_LIST_FROM_PED. Not REMOVE_FORCED_OBJECT."
}
```
