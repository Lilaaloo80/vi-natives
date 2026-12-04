---
ns: OBJECT
aliases: ["_SET_ENTITY_FLAG_ITEM_56"]
confidence: rage.tools estimate low
---
## _SET_ENTITY_FLAG_PICKUP_PLACED

```c
// 0x1CA2A6463CAA602A
void _SET_ENTITY_FLAG_PICKUP_PLACED(Entity p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04C16B40",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: (entity, BOOL): pickup component (path of PREVENT_COLLECTION_OF_PORTABLE_PICKUP) flag bit 56 of +0x28, refreshing the pickup when set; callers set it after IS_PICKUP_WEAPON_OBJECT_VALID, before HIDE_PORTABLE_PICKUP_WHEN_DETACHED and a freeze."
}
```
