---
ns: TASK
aliases: ["_IS_WORLD_ITEM_HELD_BY_PED"]
confidence: rage.tools estimate low
---
## _IS_WORLD_ITEM_INTERACTED_BY_PED

```c
// 0x9F46BFABE7E1C7B9
BOOL _IS_WORLD_ITEM_INTERACTED_BY_PED(Ped p0, Entity p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x044C0EF0",
 "calls": 2,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "LOW: true if the object is carry-blocked (14059ee00, as _GET_IS_CARRIABLE_BLOCKED_FOR_PED) or the ped's item-interaction task 0x162 holds an item/count or flag; moteldrink skips items with it beside _IS_WORLD_ITEM_CARRIED/_BUSY."
}
```
