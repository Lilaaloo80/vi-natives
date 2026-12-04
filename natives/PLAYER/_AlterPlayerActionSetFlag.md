---
ns: PLAYER
confidence: rage.tools exe-ghidra-medium
---
## _ALTER_PLAYER_ACTION_SET_FLAG

```c
// 0x8E837F46F857E020
void _ALTER_PLAYER_ACTION_SET_FLAG(Any p0, Any p1, int p2, Any p3, Any p4, Any p5, int p6, BOOL p7);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:
* **p5**:
* **p6**:
* **p7**:

## Research
```json
{
 "rva": "0x044FC620",
 "calls": 3,
 "arg_cells": 8,
 "return_cells": 0,
 "evidence": "(target, int, bool): override record +0x50 = (bool ? 0 : old) | flags (FUN_1436d7870, hash-only path writes the same field); scripts pass (target, 4, 0) and (target, 1, 0); clear twin is 0x00E2 _ALTER_PLAYER_ACTION_CLEAR_FLAG"
}
```
