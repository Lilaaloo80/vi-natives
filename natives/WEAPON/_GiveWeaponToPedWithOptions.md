---
ns: WEAPON
aliases: ["VI_GIVE_ITEM_TO_PED_ASYNC", "GIVE_WEAPON_TO_PED_WITH_OPTIONS"]
confidence: rage.tools iter1-medium
---
## _GIVE_WEAPON_TO_PED_WITH_OPTIONS

```c
// 0xF6B90B9A3B4F8493
Any _GIVE_WEAPON_TO_PED_WITH_OPTIONS(Entity p0, Any* options, Any p2, Any* p3, Any p4, Any p5, Any p6, Any p7, int typeHandle);
```

## Parameters
* **p0**:
* **options**:
* **p2**:
* **p3**:
* **p4**:
* **p5**:
* **p6**:
* **p7**:
* **typeHandle**:

## Return value

## Research
```json
{
 "rva": "0x04A87F20",
 "calls": 231,
 "arg_cells": 10,
 "return_cells": 1,
 "evidence": "0x04A87F20->0x14192ce10: RDR2 official evolved to GTA VI value-struct+async Task<int> (like adjacent GIVE_LOADOUT_TO_PED sharing queue 0x14a4a0270..280); gives weapon via 6-cell options struct (0x14aae38b8 item/hash, flags, addReason), 231 awaited calls, clean window. [skeptic: 10 cells (Ped + 6-cell by-value struct + "
}
```
