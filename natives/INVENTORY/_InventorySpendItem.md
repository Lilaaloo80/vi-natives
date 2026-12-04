---
ns: INVENTORY
aliases: ["_INVENTORY_SPAWN_ITEM"]
confidence: rage.tools iter2-medium
---
## _INVENTORY_SPEND_ITEM

```c
// 0xC18C6FA3D796192A
int _INVENTORY_SPEND_ITEM(int p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03E8B4D0",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Inventory transaction: request typed 0x23D1470118D0F6AD (item, count, reason) submitted via 142ed4920, returns a transaction id or the invalid id; shared.cs passes inventoryChangeSpendData. Sorts _SET_TRANSFER_CALLBACK < x < _SWAP."
}
```
