---
ns: ITEMDATABASE
confidence: rage.tools iter2-medium
---
## _GET_MODIFIER_ITEM_KEYS

```c
// 0x8C34ACCDBCC0A7F5
BOOL _GET_MODIFIER_ITEM_KEYS(Hash p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04A84850",
 "calls": 6,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Table 14a922f40 record by key: fills script array from its item list, true when non-empty; scripts expand a group key into item keys. MODIFIER from window (GetModificationsOfWeaponItem<x<GetModifierKeysOfObject); twin 0x505F."
}
```
