---
ns: WEAPON
confidence: rage.tools exe-ghidra-medium
---
## _REMOVE_ALL_PROJECTILES_OWNED_BY_PED

```c
// 0x3D5E3D9C92683648
void _REMOVE_ALL_PROJECTILES_OWNED_BY_PED(Ped p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03E8EF00",
 "calls": 31,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "resolves the ped, walks the projectile pool 0x1499aaf70 (141885dd0, shared with REMOVE_ALL_PROJECTILES_OF_TYPE) with an owner==ped filter and destroys matches; scripts call it on the player beside REMOVE_ALL_PROJECTILES_OF_TYPE"
}
```
