---
ns: ENTITY
confidence: rage.tools estimate low
---
## _IS_ENTITY_TIED_DOWN

```c
// 0x633C38B091D470EE
BOOL _IS_ENTITY_TIED_DOWN(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C0E540",
 "calls": 24,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: true when the entity is in the carriable list (comp 0x24, filled by 0xE949) of its attach parent; cargo scripts (saharadelivery, keysboss) test it. Noun a guess forced by window IS_ENTITY_STATIC < x < IS_ENTITY_TOUCHING_ENTITY."
}
```
