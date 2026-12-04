---
ns: MISC
aliases: ["ADD_VALID_VEHICLE_HIT_HASH"]
confidence: rage.tools iter1-medium
---
## _ADD_UNIQUE_HASH_OVERRIDE

```c
// 0x22FB932ECB86D078
void _ADD_UNIQUE_HASH_OVERRIDE(Hash p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C05140",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x03C05140->0x03c37c00 adds/updates (hash,int) pair in 4-entry global table 0x14ab46908 (count 0x14ab46928); called once as (0x5AE78897,0) in moneypartyhard.cs. Not ADD_TACTICAL_NAV_MESH_POINT; fits ADD_SHOCKING_EVENT_FOR_ENTITY..ADD_VEG_MODIFIER_SPHERE after #6/#7."
}
```
