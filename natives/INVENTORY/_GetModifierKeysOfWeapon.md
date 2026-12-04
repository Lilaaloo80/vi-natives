---
ns: INVENTORY
confidence: rage.tools estimate low
---
## _GET_MODIFIER_KEYS_OF_WEAPON

```c
// 0x63D7BB8E3FF9C42E
BOOL _GET_MODIFIER_KEYS_OF_WEAPON(int p0, Any* p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04A84920",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: (inventory id, &guid from _GET_CURRENT_PED_WEAPON_GUID, &int[]): inventory 14a922bd8 lookup, guid instance, 142ee4170 lists its modifier keys into the array; true when found. Inventory twin of 0xA090; sorts after it."
}
```
