---
ns: ENTITY
aliases: ["_GET_ENTITY_IS_FLAG_SET"]
confidence: rage.tools estimate low
---
## _GET_ENTITY_INTERACTION_ACTIVE

```c
// 0xBA0B3E22173F9FD0
BOOL _GET_ENTITY_INTERACTION_ACTIVE(Entity p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03C0A120",
 "calls": 29,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: slot<4; item comp (144fa4e80) mask +0x10|+0x108 bit slot, the mask that vetoes _GET_ENTITY_INTERACTION_ENABLED on attached children; scripts poll (e,0) then disable slot 0. Sorts _GET_ENTITY_INTERACTING_ENTITY < x < ..._ENABLED."
}
```
