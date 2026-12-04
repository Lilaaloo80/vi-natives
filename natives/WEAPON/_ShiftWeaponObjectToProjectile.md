---
ns: WEAPON
aliases: ["_SHATTER_OBJECT", "_SKIP_OBJECT_ATTACH_BLEND"]
confidence: rage.tools estimate low
---
## _SHIFT_WEAPON_OBJECT_TO_PROJECTILE

```c
// 0x77C9FD563BA89632
void _SHIFT_WEAPON_OBJECT_TO_PROJECTILE(Object p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04A95560",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: object item comp; if item interaction 0x17/0x61 is allowed, adds comp 0x1000d (and 0x1001e/0x10012) filled from the weapon item data and 1.0f; reaches a helper of _REMOVE_ALL_PROJECTILES_OWNED_BY_PED; called on a thrown_bomb weapon object held by a ped."
}
```
