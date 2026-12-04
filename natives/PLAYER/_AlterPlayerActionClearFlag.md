---
ns: PLAYER
confidence: rage.tools iter2-high
---
## _ALTER_PLAYER_ACTION_CLEAR_FLAG

```c
// 0x00E281C3F67257A4
void _ALTER_PLAYER_ACTION_CLEAR_FLAG(Hash p0, Entity p1, Any p2, Vector3 p3, int p4);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:

## Research
```json
{
 "rva": "0x044FC400",
 "calls": 1,
 "arg_cells": 7,
 "return_cells": 0,
 "evidence": "(6-cell target, int): override record +0x50 &= ~flags (FUN_1436d1c80 / FUN_1436d7a00), exact twin of _ALTER_PLAYER_ACTION_SET_FLAG (+0x50 |= flags); story000 calls (target,4) in the branch opposite SET_FLAG(target,4,0)"
}
```
