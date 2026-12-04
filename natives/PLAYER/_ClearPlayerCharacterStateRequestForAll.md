---
ns: PLAYER
aliases: ["_UNREGISTER_SCRIPT_REQUEST_FOR_ALL_PLAYERS"]
confidence: rage.tools iter2-medium
---
## _CLEAR_PLAYER_CHARACTER_STATE_REQUEST_FOR_ALL

```c
// 0x7BAA80094083D246
void _CLEAR_PLAYER_CHARACTER_STATE_REQUEST_FOR_ALL(int p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044FD630",
 "calls": 48,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "(slot, hash): walks every character record of 0x14a94b7a8 (+0x150, stride 0x170) and removes this script's (slot,hash) request via the SET_ENTITY_VISIBLE request map; all-characters form of _CLEAR_PLAYER_CHARACTER_STATE_REQUEST (player,slot,hash). Subblock."
}
```
