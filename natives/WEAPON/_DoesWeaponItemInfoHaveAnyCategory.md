---
ns: WEAPON
confidence: rage.tools estimate low
---
## _DOES_WEAPON_ITEM_INFO_HAVE_ANY_CATEGORY

```c
// 0x053DFCF9204C3328
BOOL _DOES_WEAPON_ITEM_INFO_HAVE_ANY_CATEGORY(int p0, Any* p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04A812C0",
 "calls": 4,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: same inventory/guid lookup as 0xC125 but tests the item's weapon info (+0x78) with 144aa9d50 per flag bit 1/2/4; 0x9A74 returns the same bit. activityhub passes 4 after IS_WEAPON_RIFLE, and 1. Sorts after 0xC125 by exec order."
}
```
