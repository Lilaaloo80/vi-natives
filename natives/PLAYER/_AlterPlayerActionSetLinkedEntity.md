---
ns: PLAYER
confidence: rage.tools iter2-medium
---
## _ALTER_PLAYER_ACTION_SET_LINKED_ENTITY

```c
// 0x88DEDACFB3A4908C
void _ALTER_PLAYER_ACTION_SET_LINKED_ENTITY(Hash p0, Entity p1, Any p2, Vector3 p3, Vector3 p4, Entity p5, Vector3 p6, Any p7, Any p8);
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
* **p8**:

## Research
```json
{
 "rva": "0x044FC830",
 "calls": 2,
 "arg_cells": 14,
 "return_cells": 0,
 "evidence": "(target, 8-cell link {coords, entity, offset, bytes/int}): FUN_14451c450 builds a second target and FUN_1436d74b0/FUN_1436d8130 store it at override record +0x00, the block 0xBFA8 _ALTER_PLAYER_ACTION_CLEAR_LINKED_ENTITY resets; offset (0.55,0.25,-0.25)"
}
```
