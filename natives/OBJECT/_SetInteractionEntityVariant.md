---
ns: OBJECT
confidence: rage.tools estimate low
---
## _SET_INTERACTION_ENTITY_VARIANT

```c
// 0xE7F6642277E42D09
void _SET_INTERACTION_ENTITY_VARIANT(Entity p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044C3390",
 "calls": 5,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: interaction record (comp 0x22 +0x1e0) int +0xb58 = hash, deferred add when missing, 0 clears; scripts pass 0 after _REGISTER_LOOTABLE_ENTITY, shared passes 0x80FA320F (an item-database list key). Order _SET_HELI_* < x < _SET_INTERACTION_PROMPT_TYPE."
}
```
