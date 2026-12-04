---
ns: WEAPON
aliases: ["_GET_POSSIBLE_WEAPON_AMMO_ITEMS"]
confidence: rage.tools estimate low
---
## _GET_PREDEFINED_WEAPON_AMMO_ITEMS

```c
// 0x790B3ACEB11C5D0E
void _GET_PREDEFINED_WEAPON_AMMO_ITEMS(Hash p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A856F0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: collects +0x20 hashes of items in table 14aae38b8 whose +0x28 parent item hash is the weapon into the array; shared.cs takes the min _GET_MAX_AMMO_IN_CLIP_BY_ITEM over them to top up ammo. Noun guessed; GetPredefinedVehicle<x<GetPreferred."
}
```
