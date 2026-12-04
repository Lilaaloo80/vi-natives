---
ns: PED
aliases: ["_0xF380A6478D1C5B1B", "_GET_PED_SLOT_ITEM_INTERACTION_STATE"]
confidence: rage.tools estimate low
---
## _GET_PED_USABLE_ITEM_STATE

```c
// 0xF380A6478D1C5B1B
int _GET_PED_USABLE_ITEM_STATE(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A852A0",
 "calls": 7,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: returns int +0x1c4 of the ped item/sports comp (14520f7a0, as _GET_SPORTS_PED_DATA), else 1 when the slot weapon item allows item interaction 0xd5, else 0; a script checks 0/1 while holding weapon 0x74FBF8D2. Sorts after _GET_PED_UNLIMITED_AMMO_CLIP."
}
```
