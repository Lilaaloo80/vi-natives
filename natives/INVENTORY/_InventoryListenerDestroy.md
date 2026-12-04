---
ns: INVENTORY
aliases: ["INVENTORY_INVALIDATE_ITEM_CACHE"]
confidence: rage.tools iter2-medium
---
## _INVENTORY_LISTENER_DESTROY

```c
// 0x54BBBDF3456E23C5
void _INVENTORY_LISTENER_DESTROY(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03E8AED0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "(index<2) -> vfunc +8 on the 0x1498f7f60 slot handed out by 0xE34E (_INVENTORY_LISTENER_CREATE); shared calls it when that listener's subscriber list becomes empty. Twin of the create; sorts before LOOKUP_ITEMS_ASYNC"
}
```
