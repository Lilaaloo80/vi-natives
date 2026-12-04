---
ns: INVENTORY
aliases: ["_INVENTORY_APPLY_AWARD", "_INVENTORY_COMMIT_ITEM_ADD"]
confidence: rage.tools iter2-medium
---
## _INVENTORY_COMMIT_BUY_AWARD

```c
// 0x805257DB900F3DE4
int _INVENTORY_COMMIT_BUY_AWARD(int p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03E89760",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Inventory transaction: request typed 0x00447D103C1B7C54, converted, validated and run by executor 142ed5180, returns the transaction result; shared.cs passes inventoryChangeBuyAwardData. Sorts _INVENTORY_CHECK_HAS_AWARD < x < COMMIT_ITEM_*."
}
```
