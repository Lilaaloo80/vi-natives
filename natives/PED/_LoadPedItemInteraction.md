---
ns: PED
aliases: ["_LAUNCH_PED_ITEM_INTERACTION", "_LAUNCH_PED_ACTION"]
confidence: rage.tools iter2-medium
---
## _LOAD_PED_ITEM_INTERACTION

```c
// 0x5D521227FB0FD2B6
int _LOAD_PED_ITEM_INTERACTION(Ped p0, int p1, Hash p2, int p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Return value

## Research
```json
{
 "rva": "0x044C10F0",
 "calls": 27,
 "arg_cells": 5,
 "return_cells": 1,
 "evidence": "Looks the hash up in the item-interaction table 0x14ab72eb8 (fed by _GET_MOBILE_PHONE_ITEM_INTERACTION_FOR_STATE), allocates a 0x680 object, adds it to the ped component _UNLOAD_PED_ITEM_INTERACTION frees; returns id or -1. KEEP_PED..LOWER_PED."
}
```
