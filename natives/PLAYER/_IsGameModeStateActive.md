---
ns: PLAYER
aliases: ["_IS_FLAG_SET_IN_GAME_STATE", "_IS_GAME_STATE_FLAG_SET"]
confidence: rage.tools estimate low
---
## _IS_GAME_MODE_STATE_ACTIVE

```c
// 0x81CF99FFBB51FFFD
BOOL _IS_GAME_MODE_STATE_ACTIVE();
```

## Return value

## Research
```json
{
 "rva": "0x04502BD0",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: leaf, returns byte +0x17a of singleton 0x147b943c8, written only by setter 0x644F (_TOGGLE_GAME_MODE_STATE); gamemodes calls the setter when they differ. Noun shared with setter; meaning unknown."
}
```
