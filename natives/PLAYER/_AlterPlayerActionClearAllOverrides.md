---
ns: PLAYER
confidence: rage.tools iter2-medium
---
## _ALTER_PLAYER_ACTION_CLEAR_ALL_OVERRIDES

```c
// 0xAE27153E35C785F7
void _ALTER_PLAYER_ACTION_CLEAR_ALL_OVERRIDES(Hash p0, Entity p1, Any p2, Vector3 p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x044FC3A0",
 "calls": 2,
 "arg_cells": 6,
 "return_cells": 0,
 "evidence": "(6-cell action target): removes the whole override record for (hash,target) from library 0x14a9b3e18 (+0x7CD0 map / FUN_1436d8700) and frees it; scripts pass (0x0D8F68CC, empty target) on cleanup. Sorts ClearAllFlags<this<ClearFlag"
}
```
