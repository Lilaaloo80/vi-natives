---
ns: WEAPON
aliases: ["_SET_DEPLOYED_WEAPON_AMMO_IN_CLIP"]
confidence: rage.tools exe-ghidra-medium
---
## _SET_DEPLOYED_WEAPON_AMMO_INDEX

```c
// 0x2EC787B5B6839B3A
BOOL _SET_DEPLOYED_WEAPON_AMMO_INDEX(Object weaponObject, int index);
```

## Parameters
* **weaponObject**:
* **index**:

## Return value

## Research
```json
{
 "rva": "0x04A8EDD0",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "(weapon object,int)->bool: weapon component of the object, _SET_AMMO_TYPE_FOR_PED_WEAPON_OBJECT-shared fn selects ammo entry n of the weapon's ammo table, returns current index (+0x14) == n; scripts call (obj,0) after setting ammo_sniper."
}
```
