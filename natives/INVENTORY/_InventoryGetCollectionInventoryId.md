---
ns: INVENTORY
aliases: ["INVENTORY_GET_FREE_SLOT_COUNT", "_INVENTORY_GET_GLOBAL_INVENTORY_ID"]
confidence: rage.tools iter2-medium
---
## _INVENTORY_GET_COLLECTION_INVENTORY_ID

```c
// 0x8F1FD60C134D4A0C
int _INVENTORY_GET_COLLECTION_INVENTORY_ID(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E8A1A0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "index<5: returns +0x80 of the 0x88-byte item-collection slot, where _INVENTORY_CREATE_ITEM_COLLECTION_WITH_FILTER stores its inventoryId (-1 = free slot); else -1. Window CHILDREN_IN_SLOT_COUNT..GET_GUID_FROM_ITEMID."
}
```
