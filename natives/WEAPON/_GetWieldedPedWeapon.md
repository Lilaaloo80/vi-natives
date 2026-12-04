---
ns: WEAPON
confidence: rage.tools estimate low
---
## _GET_WIELDED_PED_WEAPON

```c
// 0x16960EE3286DA07D
Hash _GET_WIELDED_PED_WEAPON(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04A87D80",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: 3/1. Fills a weapon filter (bool at +6 = p1) and runs the GET_BEST_PED_WEAPON chooser 141323950; returns entry +0x78->+0x20 weapon hash or 0. story000 stores it for a perschar ped. Window GET_WEAPONTYPE_GROUP..GIVE_LOADOUT_TO_PED; noun guessed."
}
```
