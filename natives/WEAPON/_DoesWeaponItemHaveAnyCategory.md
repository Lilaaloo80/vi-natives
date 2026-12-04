---
ns: WEAPON
confidence: rage.tools estimate low
---
## _DOES_WEAPON_ITEM_HAVE_ANY_CATEGORY

```c
// 0xC1250C5A07910E4B
BOOL _DOES_WEAPON_ITEM_HAVE_ANY_CATEGORY(int p0, Any* p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04A81260",
 "calls": 4,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: inventory by id (DAT_14a922bd8), item by guid, 144ab6600 tests item tags per flag bit 1/2/4 (any match). Twin of 0x053D which tests the weapon info; moneykidnap passes 4 before SET_CURRENT_PED_WEAPON. Window DOES_VOLUME_EXIST..EXPLODE_PROJECTILES."
}
```
