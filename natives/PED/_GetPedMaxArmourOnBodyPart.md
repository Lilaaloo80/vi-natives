---
ns: PED
aliases: ["VI_GET_PED_VITAL_MAX", "GET_PED_LASSO_HOGTIE_FLAG"]
confidence: rage.tools r1-medium
---
## _GET_PED_MAX_ARMOUR_ON_BODY_PART

```c
// 0x9B2B5774602469A3
float _GET_PED_MAX_ARMOUR_ON_BODY_PART(Ped p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04BCD1B0",
 "calls": 82,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Demoted: (ped,part 0-5)->float from armour record 0x142b84b60 (+4, default const), not a lasso BOOL. Scripts refill with _SET_PED_ARMOUR_ZONE_HEALTH(ped, this(ped,i), i) and test armour-on-part >= it. Fits KNOWN_LOOT_TABLES<x<MAX_BASE_HEALTH."
}
```
