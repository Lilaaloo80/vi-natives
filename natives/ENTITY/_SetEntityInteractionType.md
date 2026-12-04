---
ns: ENTITY
confidence: rage.tools iter2-medium
---
## _SET_ENTITY_INTERACTION_TYPE

```c
// 0xC04F27725C76C9D0
void _SET_ENTITY_INTERACTION_TYPE(Entity p0, int p1, Hash p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03C142B0",
 "calls": 52,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "slot<4: hash +0x188+slot*4 of interaction comp 0x22 (0 clears) - the field _CLEAR_ENTITY_INTERACTION_SLOT_TYPE zeroes, its setter twin; 52 calls after _REGISTER_ENTITY_INTERACTION; sorts TRIGGER_DISTANCE..VARIANT_ENABLED."
}
```
