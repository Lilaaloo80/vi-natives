---
ns: ENTITY
aliases: ["_SET_ENTITY_INTERACTION_ANIM"]
confidence: rage.tools estimate low
---
## _SET_ENTITY_INTERACTION_END_ANIM

```c
// 0x8414D42F14B206A7
void _SET_ENTITY_INTERACTION_END_ANIM(Entity p0, int slot, Hash animHash);
```

## Parameters
* **p0**:
* **slot**:
* **animHash**:

## Research
```json
{
 "rva": "0x03C13E60",
 "calls": 11,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "LOW: (entity, slot<4, hash) stores the hash per slot at +0x8C8 of the carriable comp (queued as 0x22 if missing). _ANIM sorted before _BLIP; END_ANIM sorts Enabled<X<Enforced. END is a guess."
}
```
