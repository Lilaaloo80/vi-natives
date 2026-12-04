---
ns: ENTITY
aliases: ["_SET_ENTITY_INTERACTION_VARIANT_ENABLED"]
confidence: rage.tools iter2-medium
---
## _SET_ENTITY_INTERACTION_VARIANT

```c
// 0xF96D675C5F6AC723
void _SET_ENTITY_INTERACTION_VARIANT(Entity p0, Hash p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03C14310",
 "calls": 77,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "Interaction comp 0x22 (queued if missing): +0x888 = hash, bit 13 of +0x180 = BOOL, hash 0 clears; exactly what 0x31FE (_CLEAR_ENTITY_INTERACTION_TYPE) zeroes. Scripts pass Hash(\"pickup_generic\"),1 on lootables. Must sort after _SET_ENTITY_INTERACTION_TYPE."
}
```
