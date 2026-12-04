---
ns: ENTITY
aliases: ["_EVALUATE_ENTITY_DAMAGE_STATE"]
confidence: rage.tools estimate low
---
## _ENTITY_GET_DAMAGE_STATE

```c
// 0x8F48D5374B35B565
int _ENTITY_GET_DAMAGE_STATE(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C08070",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: returns int +0x90 of the damage-tracker component (whose +0x80 _GET_ENTITY_MOST_RECENT_DAMAGER reads); shop script tests ==3/4/5 once on a tagged ped. Sorts _ENSURE_ENTITY_IS_HIGH_PRIORITY < x < _ENTITY_IS_IN_ANY_SCRIPTED_SCENE."
}
```
