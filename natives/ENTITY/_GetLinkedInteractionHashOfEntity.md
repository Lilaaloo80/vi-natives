---
ns: ENTITY
aliases: ["_GET_LINKED_ITEM_HASH_OF_ENTITY"]
confidence: rage.tools iter1-medium
---
## _GET_LINKED_INTERACTION_HASH_OF_ENTITY

```c
// 0x3BFBC0CDD9318DB2
Hash _GET_LINKED_INTERACTION_HASH_OF_ENTITY(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C0B790",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "0x03C0B790->0x03c2e6a0 reads Hash +0x208 of entity interaction comp 0x144fa4e80 (shared w/ _GET_ENTITY_INTERACTION_ENABLED); story000.cs:174234 checks ==Hash(\"vault\") in robbery handler. Not GET_LAST_MATERIAL_HIT_BY_ENTITY; fits GetLevel..GetList micro-window."
}
```
