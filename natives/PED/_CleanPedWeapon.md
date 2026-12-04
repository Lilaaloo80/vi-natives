---
ns: PED
confidence: rage.tools estimate low
---
## _CLEAN_PED_WEAPON

```c
// 0x3F2BDF2ECE34FAD6
void _CLEAN_PED_WEAPON(Ped p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BC76A0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: (ped): ped weapon comp -> held weapon object (+0x18, as GET_WEAPON_OBJECT_FROM_PED), refreshes it and stamps its object comp +0x18 with the current time; shared.cs on player when not arrested, beside _REMOVE_ALL_PROJECTILES_OWNED_BY_PED"
}
```
