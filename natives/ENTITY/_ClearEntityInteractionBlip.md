---
ns: ENTITY
aliases: ["_CLEAR_ENTITY_ATTACHED_BLIP"]
confidence: rage.tools iter2-medium
---
## _CLEAR_ENTITY_INTERACTION_BLIP

```c
// 0x1EF22F2F686C14C4
void _CLEAR_ENTITY_INTERACTION_BLIP(Entity p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C06100",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Interaction comp 0x22 (140a0aa60) -> +0x1e0 record (141bffd90): int +0xb60 = 0, the field _SET_ENTITY_INTERACTION_BLIP (0xA91F) writes; twin clear. Sorts _CLEAR_ENTITY_INTERACTION_BLIP < ..._CONTEXT < ..._SLOT_ANIM in exe order."
}
```
