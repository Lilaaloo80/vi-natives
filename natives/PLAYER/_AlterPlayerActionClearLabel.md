---
ns: PLAYER
aliases: ["_ADD_TARGET_FOR_PLAYER_ACTION_HASH"]
confidence: rage.tools iter2-high
---
## _ALTER_PLAYER_ACTION_CLEAR_LABEL

```c
// 0x9CC36EC490BF8052
void _ALTER_PLAYER_ACTION_CLEAR_LABEL(Hash p0, Entity p1, Any p2, Vector3 p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x044FC470",
 "calls": 11,
 "arg_cells": 6,
 "return_cells": 0,
 "evidence": "(6-cell target): resets the label string at override record +0x60 (FUN_1436d1cd0), the field _ALTER_PLAYER_ACTION_SET_LABEL writes; frees the record when empty; 11 cleanup calls with tagged items/vehicles"
}
```
