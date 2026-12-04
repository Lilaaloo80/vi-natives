---
ns: ENTITY
aliases: ["_SET_ENTITY_INTERACTION_FORCED"]
confidence: rage.tools estimate low
---
## _SET_ENTITY_INTERACTION_ENFORCED

```c
// 0xBEA341AD3E2DBFFF
void _SET_ENTITY_INTERACTION_ENFORCED(Entity p0, int p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03C13EC0",
 "calls": 86,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "LOW: (entity, slot<4, BOOL): carriable component 0x21 slot toggled through 1407394b0/500/520 with source code 2 and a per-slot bit at +0x64; scripts clear slots 1,2 on cash props. Noun chosen to sort between DETACH_MODE/ENABLED and _ENTITY."
}
```
