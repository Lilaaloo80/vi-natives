---
ns: WEAPON
aliases: ["_GET_DEFAULT_AMMO_TYPES_FOR_INVENTORY_WEAPON"]
confidence: rage.tools iter2-medium
---
## _GET_DEFAULT_AMMO_LIST_FOR_INVENTORY_ITEM

```c
// 0x9149E478C9BDF1F4
BOOL _GET_DEFAULT_AMMO_LIST_FOR_INVENTORY_ITEM(int p0, Any* p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04A82AF0",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Inventory id + guid -> item weapon info (+0x78->+0x28); 144ab3340 (shared only with peer _GET_DEFAULT_AMMO_LIST_FOR_WEAPON_OBJECT, next handler) copies the info's +0x110 hash list to the script array. Between _GET_DEFAULT_AMMO_ITEM_FOR_WEAPON and that peer."
}
```
