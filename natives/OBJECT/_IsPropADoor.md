---
ns: OBJECT
aliases: ["_IS_PROP_PICKUP"]
confidence: rage.tools iter2-medium
---
## _IS_PROP_A_DOOR

```c
// 0xB462B7D1CCF5FD3E
BOOL _IS_PROP_A_DOOR(Object p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CD4860",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Resolves object, tests handle +0x9c for component slot 5 (table +0x50), the same door component _GET_DOOR_ENTITY_HEALTH and _OVERRIDE_DOOR_SPEED read. story000 asks it beside _IS_DYNAMIC_OBJECT on a ped's colliding object. PROP forced by IsPedUsingDoor..IsScreenFadedIn."
}
```
