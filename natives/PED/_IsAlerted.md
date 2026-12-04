---
ns: PED
aliases: ["_IS_AI_FLAG_SET_FOR_PED"]
confidence: rage.tools estimate low
---
## _IS_ALERTED

```c
// 0x8AE0D845F1506E70
BOOL _IS_ALERTED(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E8B9D0",
 "calls": 11,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: law/witness ped component 0x4c (shared with _MAKE_PED_REPORT_CRIME, _GET_WITNESS_INFO_FOR_PED) +0x18 bit 5; same impl 143ea0360 as _IS_PED_ALERTED. Scripts make the ped report a crime only when false. Sits _INVENTORY_VALIDATE_ITEM_LIST<x<IS_AREA_OCCUPIED."
}
```
