---
ns: INVENTORY
aliases: ["_INVENTORY_SET_CHILD_QUERY_PARAMS", "_INVENTORY_SET_TRANSACTION_REQUEST_INFO"]
confidence: rage.tools iter2-medium
---
## _INVENTORY_SET_TRANSACTION_ITEM_COLLECTION_INFO

```c
// 0xDBEAF62AAB3C57DD
BOOL _INVENTORY_SET_TRANSACTION_ITEM_COLLECTION_INFO(int p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03E8B350",
 "calls": 45,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Same 0xB28E info object and same +0x114..+0x13c fields as 0xB48F, but on item-collection slot 0x1498f7378[id<15] (CREATE_ITEM_COLLECTION table); scripts call it after _VALIDATE_ITEM_LIST, before APPLY_ITEM_COLLECTION. Sorts SetTransactionInfo<X<SetTransfer"
}
```
