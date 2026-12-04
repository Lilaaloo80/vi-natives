---
ns: INVENTORY
aliases: ["_REMOVE_INVENTORY_AMMO_BY_GUID"]
confidence: rage.tools estimate low
---
## _REMOVE_INVENTORY_GUID_FOR_MOVE

```c
// 0xD7510256C5C1AE15
int _REMOVE_INVENTORY_GUID_FOR_MOVE(int p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04A8BF40",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: removes the guid item via 141794cb0 (reason 0x7F13EB4A, flag 0) and returns the transaction id; shared.cs logs its result with reason 'moved' where sibling 0x3785/0x462A log 0x8F86DE4F/'default'. Window < REMOVE_INVENTORY_ITEM_BY_GUID"
}
```
