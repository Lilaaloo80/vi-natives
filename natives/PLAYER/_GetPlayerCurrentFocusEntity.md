---
ns: PLAYER
aliases: ["_GET_PLAYER_CURRENT_TARGET_IF_VEHICLE"]
confidence: rage.tools iter2-high
---
## _GET_PLAYER_CURRENT_FOCUS_ENTITY

```c
// 0xC60B3730990C83E4
BOOL _GET_PLAYER_CURRENT_FOCUS_ENTITY(Player p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04500AF0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Local player only: fills the focus record with FUN_143532c70 (only shared with _GET_PLAYER_CURRENT_FOCUS_INFO; player +0x10c8/+0x10e8 targets), validates it and writes the type-2 entity to out. Sits between _GET_PLAYER_CHARACTER_HASH and that FOCUS_INFO."
}
```
