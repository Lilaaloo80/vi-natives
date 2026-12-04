---
ns: WEAPON
aliases: ["_GET_AMMO_TYPES_FOR_PED_WEAPON"]
confidence: rage.tools iter1-medium
---
## _GET_AMMO_TYPES_FOR_PED

```c
// 0x71442C4A7E303719
Any _GET_AMMO_TYPES_FOR_PED(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A81D50",
 "calls": 5,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "0x04A81D50 (impl 0x04ab49f0): takes only (Ped ped) (2/1 cells, no weapon arg); resolves ped inventory 0x1450ab0d0, iterates all carried weapons and builds deduplicated Hash[] of ammo types (billionairemotel foreach, robberbankjob .Length); precedes _FOR_WEAPON_ITEM/TYPE."
}
```
