---
ns: PED
aliases: ["_SET_WEAPON_GROUP_DAMAGE_BLOCKED_FOR_PED", "_SET_BLOCK_DAMAGE_FROM_WEAPON_GROUP"]
confidence: rage.tools iter1-medium
---
## _SET_WEAPON_GROUP_DAMAGE_BLOCKED

```c
// 0x5A3D1D7221172CF5
void _SET_WEAPON_GROUP_DAMAGE_BLOCKED(Ped p0, Hash weaponGroup, BOOL toggle);
```

## Parameters
* **p0**:
* **weaponGroup**:
* **toggle**:

## Research
```json
{
 "rva": "0x04BDBD90",
 "calls": 2,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "0x04BDBD90->0x04BDF050 finds/inserts weaponGroup hash in sorted map +0xB8/+0xC0 of ped damage config (same map as _SET_DAMAGE_MODIFIER_FOR_WEAPON_GROUP) and toggles flag bit 0 (+0xC); coastguardcargoship.cs toggles Hash(\"group_launcher\"); fits SetWeaponGroup window."
}
```
