---
ns: INVENTORY
aliases: ["_INVENTORY_APPLY_ITEMS"]
confidence: rage.tools estimate low
---
## _INVENTORY_COMMIT_ITEMS

```c
// 0x33A0BCDC3D828DE9
int _INVENTORY_COMMIT_ITEMS(int p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03E899A0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: inventory transaction: request typed 0x9B813A27962797A4 converted into the large request (14655d0f0), no validation, executor 142ed1540 shared with _INVENTORY_COMMIT_ITEM_REQUEST; same shared.cs dispatcher as buy-award/spend. Kind unknown."
}
```
