---
ns: INVENTORY
confidence: rage.tools iter2-medium
---
## _INVENTORY_TRY_GET_ITEMS_BY_PATHSET_DEEP

```c
// 0x516AB3462C14431D
BOOL _INVENTORY_TRY_GET_ITEMS_BY_PATHSET_DEEP(int p0, int p1, Hash p2, Any* p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Return value

## Research
```json
{
 "rva": "0x03E8B6D0",
 "calls": 2,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "Same signature and caller as _INVENTORY_TRY_GET_ITEMS_BY_PATHSET (next handler): resolves the pathset (143338d40), walks it with the recursive iterator and fills the guid array; shared.cs picks it when a deep flag is set."
}
```
