---
ns: WEAPON
aliases: ["_GET_CURRENT_PED_WEAPON_AMMO_TYPE"]
confidence: rage.tools exe-ghidra-medium
---
## _GET_CURRENT_AMMO_TYPE_OF_PED_WEAPON_OBJECT

```c
// 0xCAA011EC8184E65B
Hash _GET_CURRENT_AMMO_TYPE_OF_PED_WEAPON_OBJECT(Ped p0, Object weaponObject);
```

## Parameters
* **p0**:
* **weaponObject**:

## Return value

## Research
```json
{
 "rva": "0x04A82650",
 "calls": 4,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "Needs the ped's weapon inventory and the object's weapon component, then the current ammo entry (SetAmmoInClip helper, index -1) and returns its +0x20 hash. bankheistfinale compares it with an ammo hash. [RDR2 same native: _GET_CURRENT_PED_WEAPON_AMMO_TYPE] [RDR2 same native: _GET_CURRENT_PED_WEAPON_AMMO_TYPE] [RDR2 sa"
}
```
