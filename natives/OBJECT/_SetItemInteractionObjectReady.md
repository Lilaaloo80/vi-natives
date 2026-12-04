---
ns: OBJECT
confidence: rage.tools estimate low
---
## _SET_ITEM_INTERACTION_OBJECT_READY

```c
// 0xE9ED1A8859FB5412
void _SET_ITEM_INTERACTION_OBJECT_READY(Entity p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044C3620",
 "calls": 6,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: 2/0; object only (type 4): sets component 0x22 byte +0x2b0 = 1, deferring when the component is missing. clubdeal calls it after TASK_CARRIABLE and FREEZE_ENTITY_POSITION on loot props. Sorts _SET_ITEM_INTERACTION_HASH < x < _STATE."
}
```
