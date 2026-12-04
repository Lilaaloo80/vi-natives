---
ns: WEAPON
confidence: rage.tools exe-ghidra-official
---
## EXPLODE_PROJECTILES

```c
// 0x2A22DD533106013E
void EXPLODE_PROJECTILES(Ped p0, Hash weaponHash);
```

## Parameters
* **p0**:
* **weaponHash**:

## Research
```json
{
 "rva": "0x04A81580",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Looks up the weapon info by hash, needs ammo kind 3 (projectile) of class 0xE58DB361, then walks the projectile pool with a filter on the owner ped and detonates each; scripts call it with a ped and a weapon hash after _TASK_USE_WEAPON."
}
```
