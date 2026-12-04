---
ns: PED
aliases: ["RESET_FACIAL_IDLE_ANIM", "_RESET_APPLIED_INJURIES_ON_PED"]
confidence: rage.tools iter2-medium
---
## _RESET_BODY_PART_ARMOUR_FOR_PED

```c
// 0x45B71D2E50847A12
void _RESET_BODY_PART_ARMOUR_FOR_PED(Ped p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BD4B00",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "For each ped health-config entry with part<6 rewrites the armour slot comp +0x188+part*0x18 (the record of _GET_PED_ARMOUR_ON_BODY_PART): new max, current kept in ratio, slot cleared if the item check fails. Story calls it after removing outfit items."
}
```
