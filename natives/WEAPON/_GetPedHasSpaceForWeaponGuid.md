---
ns: WEAPON
aliases: ["_GET_PED_HAS_AMMO_FOR_WEAPON_GUID"]
confidence: rage.tools iter1-medium
---
## _GET_PED_HAS_SPACE_FOR_WEAPON_GUID

```c
// 0xD1850149DD0BAE01
BOOL _GET_PED_HAS_SPACE_FOR_WEAPON_GUID(Ped p0, Any* weaponGuid);
```

## Parameters
* **p0**:
* **weaponGuid**:

## Return value

## Research
```json
{
 "rva": "0x04A85090",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "0x04A85090 (impl 0x04aae990): resolves ped inventory & weaponGuid item, calls FUN_141614b50 (shared w/ 0xD682BA28) comparing carried count (FUN_140d52a40) vs carry-slot capacity for categories 1..3 (returns count<cap, not ammo); sorts cleanly in GET_PED_* window."
}
```
