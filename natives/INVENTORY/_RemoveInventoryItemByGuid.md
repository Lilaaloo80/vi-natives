---
ns: INVENTORY
confidence: rage.tools iter2-medium
---
## _REMOVE_INVENTORY_ITEM_BY_GUID

```c
// 0x3785B81DE362C478
int _REMOVE_INVENTORY_ITEM_BY_GUID(int p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04A8BFA0",
 "calls": 4,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "(inventoryId, guid*)->int: inventory map 0x14A922BD8 record, resolves guid to item, removes it via the _REMOVE_PED_WEAPONS_OF_TYPE remover (rec+400, reason 0x8F86DE4F), returns result; sorts between _REMOVE_INVENTORY_AMMO_BY_GUID and _ITEMS_BY_GUID"
}
```
