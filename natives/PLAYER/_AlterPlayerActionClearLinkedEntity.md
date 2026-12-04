---
ns: PLAYER
confidence: rage.tools iter2-high
---
## _ALTER_PLAYER_ACTION_CLEAR_LINKED_ENTITY

```c
// 0xBFA8DF38322848BE
void _ALTER_PLAYER_ACTION_CLEAR_LINKED_ENTITY(Hash p0, Entity p1, Any p2, Vector3 p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x044FC4D0",
 "calls": 1,
 "arg_cells": 6,
 "return_cells": 0,
 "evidence": "(6-cell target): resets the target block at override record +0x00 (FUN_1436d1c60: mode 5, handle 0x1ffff), the block _ALTER_PLAYER_ACTION_SET_LINKED_ENTITY fills; one call (0x4D4533C1, tagged ped) at mission step end"
}
```
