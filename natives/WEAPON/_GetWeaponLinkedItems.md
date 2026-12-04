---
ns: WEAPON
confidence: rage.tools estimate low
---
## _GET_WEAPON_LINKED_ITEMS

```c
// 0x5908565E92A7BEBF
void _GET_WEAPON_LINKED_ITEMS(Hash p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A87B20",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: binary-searches the item table DAT_14aae38b8 (shared with _GET_AMMO_TYPES_FOR_WEAPON_ITEM) by hash, needs item +0x19==1, copies the item's own +0x34/+0x38 list of item hashes into the script array; shared.cs reads its length. Noun guessed."
}
```
