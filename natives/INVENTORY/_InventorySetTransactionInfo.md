---
ns: INVENTORY
aliases: ["_INVENTORY_SET_TRANSACTION_DATA"]
confidence: rage.tools iter2-medium
---
## _INVENTORY_SET_TRANSACTION_INFO

```c
// 0xB48FBC6D23CF4507
BOOL _INVENTORY_SET_TRANSACTION_INFO(int p0, int p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x03E8B290",
 "calls": 8,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "(inventory, transaction id from a commit/sell, object type 0xB28E5FA5CA551F78 {vendor hash e.g. 'tyrone', action e.g. 'sell', 2 ints, guid}) copied into the transaction record +0x114..+0x13c; called right after the commit. Exe SetItemChangedCallback<X"
}
```
