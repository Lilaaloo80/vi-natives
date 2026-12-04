---
ns: WEAPON
confidence: rage.tools iter1-medium
---
## _GET_DEFAULT_AMMO_ITEM_FOR_WEAPON

```c
// 0x2E5B68EBD9A750A6
Hash _GET_DEFAULT_AMMO_ITEM_FOR_WEAPON(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A82A90",
 "calls": 78,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "0x04A82A90 (impl 0x04ab3470): weapon info lookup SharedBy57_AddExplosion(weaponHash) returns field +0x70 (1/1 cells); 78 calls test result w/ _ITEMDATABASE_IS_KEY_VALID (24x) in shared/gamemodes/gunshoptutorial/motelwakeup; precedes _GET_DEFAULT_AMMO_LIST/TYPE."
}
```
