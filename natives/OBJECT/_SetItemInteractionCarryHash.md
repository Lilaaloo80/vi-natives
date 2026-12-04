---
ns: OBJECT
aliases: ["_SET_ITEM_INTERACTION_ENTITY_MODE"]
confidence: rage.tools estimate low
---
## _SET_ITEM_INTERACTION_CARRY_HASH

```c
// 0x5CDA93460596EBD1
void _SET_ITEM_INTERACTION_CARRY_HASH(Object p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044C3560",
 "calls": 4,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: object-only, interaction comp 0x21 int +0xa80 (next to the +0xa78 loot hash) = value, deferred when comp missing; keysbosscleanup passes 0x58B8D27E right after TASK_CARRIABLE. Sorts before _SET_ITEM_INTERACTION_HASH."
}
```
