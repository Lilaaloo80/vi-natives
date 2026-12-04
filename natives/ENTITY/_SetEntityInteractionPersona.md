---
ns: ENTITY
aliases: ["_0x21B3BCF476A90367"]
confidence: rage.tools estimate low
---
## _SET_ENTITY_INTERACTION_PERSONA

```c
// 0x21B3BCF476A90367
void _SET_ENTITY_INTERACTION_PERSONA(Entity p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044C2F50",
 "calls": 14,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: carriable comp 0x21 int +0x560 = hash (deferred create when missing), 0 clears. emergentrobbery sets (player, Hash(\"tough\")) and 0 at cleanup. Sibling of _SET_INTERACTION_PROMPT_TYPE (+0xa78); noun guessed."
}
```
