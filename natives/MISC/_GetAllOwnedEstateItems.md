---
ns: MISC
aliases: ["GET_ITEM_COST_DATA", "_GET_ALL_PROPERTIES"]
confidence: rage.tools estimate low
---
## _GET_ALL_OWNED_ESTATE_ITEMS

```c
// 0xDD2D3F7F25C4288A
Any _GET_ALL_OWNED_ESTATE_ITEMS();
```

## Return value

## Research
```json
{
 "rva": "0x0445DAB0",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: local player's estate record (142b22440) -> owned-estate filler 1415b2b10 with kind 5 (as 9C2D) -> array of inventory-item records (class 0x3F824810, the class _INVENTORY_TRY_GET_ITEMS_BY_PATHSET returns). Kind 5 may be vehicles"
}
```
