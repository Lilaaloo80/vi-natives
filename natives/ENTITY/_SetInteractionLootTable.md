---
ns: ENTITY
aliases: ["_SET_INTERACTION_PROMPT_TYPE"]
confidence: rage.tools estimate low
---
## _SET_INTERACTION_LOOT_TABLE

```c
// 0x44726F38EDF74992
void _SET_INTERACTION_LOOT_TABLE(Entity p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044C33F0",
 "calls": 10,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: dynamic entity interaction comp 0x21 int +0xa78 = hash (0 clears, deferred when comp missing). 9 of ~11 sites follow _REGISTER_LOOTABLE_ENTITY; collectables pass _COLLECTABLE_GET_ASSOCIATED_HASH. Window SetInteractionEntityVariant..SetItemColourTint."
}
```
