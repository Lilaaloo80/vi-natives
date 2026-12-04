---
ns: ENTITY
confidence: rage.tools estimate low
---
## _SET_ENTITY_INTERACTION_STATE

```c
// 0x204CB3441F2E2F57
void _SET_ENTITY_INTERACTION_STATE(Entity p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C14190",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: interaction comp 0x22 int +0x8b8 (queued add when missing; 0 writes only if present). Scripts pass 1 or 2 beside _SET_ENTITY_INTERACTION_STYLE and _FLAGS on loot props; sorts before STYLE."
}
```
