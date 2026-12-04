---
ns: ENTITY
aliases: ["_SET_SHOULD_ENTITY_GLOW"]
confidence: rage.tools estimate low
---
## _SET_SHOULD_PHYSICS_PROTECT_ENTITY

```c
// 0x444E2D56C3138C38
void _SET_SHOULD_PHYSICS_PROTECT_ENTITY(Entity p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C161A0",
 "calls": 20,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: physics comp (1450bb780, shared with _GET_ENTITY_MASS/_FORCE_SHATTER_ENTITY) byte +0x205 bit 1. Set on loot bags after TASK_CARRIABLE, an invincible prop, player ped during scuffles, cleared after. Window _SET_SHOULD_ENTITY_BE_TARGETABLE.._SET_SIGN."
}
```
