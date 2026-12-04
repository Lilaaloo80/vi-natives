---
ns: ENTITY
confidence: rage.tools estimate low
---
## _GET_IS_CARRYING_ENTITY

```c
// 0xDBA0C219686F9FE8
BOOL _GET_IS_CARRYING_ENTITY(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C0B190",
 "calls": 176,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: dynamic entity -> ped carry/attachment component (shared with _GET_FIRST_ENTITY_PED_IS_CARRYING) byte +0x134. Scripts test PLAYER_PED_ID, then read the carried entity. Sorts after _GET_IS_CARRIABLE_ENTITY_BLOCKED, before 0xC422."
}
```
