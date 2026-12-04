---
ns: INVENTORY
aliases: ["INVENTORY_REMOVE_INVENTORY_ITEM_WITH_ITEMID"]
confidence: rage.tools r1-medium
---
## _INVENTORY_GET_KIT_ITEM_DATA_AT_INDEX

```c
// 0x0328E842CB0780BF
BOOL _INVENTORY_GET_KIT_ITEM_DATA_AT_INDEX(int p0, Hash p1, int p2, Any* p3);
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
 "rva": "0x03E8A7C0",
 "calls": 29,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "Read-only: item by id, kind 5/6, index<count, copies 0xd8-byte entry (guids, quantity, flags) to out; scripts loop i<_INVENTORY_GET_ALL_KIT_INFO count. RDR2 community REMOVE name broke window; fits Get..IsInventoryItemEquipped."
}
```
