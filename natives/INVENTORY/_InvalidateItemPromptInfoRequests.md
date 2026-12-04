---
ns: INVENTORY
aliases: ["_INTERRUPT_CARRIABLE_INTERACTIONS"]
confidence: rage.tools iter2-medium
---
## _INVALIDATE_ITEM_PROMPT_INFO_REQUESTS

```c
// 0xE349AAF564B186C4
void _INVALIDATE_ITEM_PROMPT_INFO_REQUESTS();
```

## Research
```json
{
 "rva": "0x03E89230",
 "calls": 39,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "Under lock 149c3b600 walks the list _SET_ITEM_PROMPT_INFO_REQUEST fills (149c3b620) and zeroes state +0x60 (2=applied) of every entry not flagged persistent (+0x69). Cleanup calls. HitPoolCueBall < x < InventoryAddItemByGuid."
}
```
