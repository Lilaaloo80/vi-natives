---
ns: PLAYER
aliases: ["_ALTER_PLAYER_ACTION_TARGET"]
confidence: rage.tools iter2-medium
---
## _ALTER_PLAYER_ACTION_CLEAR_ALL_FLAGS

```c
// 0xB15D6906AA057EBD
void _ALTER_PLAYER_ACTION_CLEAR_ALL_FLAGS(Hash p0, Entity p1, Any p2, Vector3 p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x044FC340",
 "calls": 2,
 "arg_cells": 6,
 "return_cells": 0,
 "evidence": "(6-cell action target {hash,entity,coords}): sets override record +0x50 = 0 (FUN_1436d1c90), the flags word _ALTER_PLAYER_ACTION_SET_FLAG ORs; frees the record once empty. Must sort before CLEAR_ALL_OVERRIDES at 0x...3A0, so not TARGET"
}
```
