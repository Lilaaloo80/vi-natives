---
ns: PLAYER
aliases: ["_COMPLETE_PLAYER_ACTION", "_CLOSE_HELD_INTERACTION"]
confidence: rage.tools r1-high
---
## _CLEAR_PLAYER_ACTION_ICON

```c
// 0xB9A521A73F697B8F
void _CLEAR_PLAYER_ACTION_ICON(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044FD220",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Queues a null-command removal of class 0xAB7F7A6D on library +0x6F90; that is the IsA id of vtable 146625bd0, the command _SET_PLAYER_ACTION_ICON queues. Clear twin of that setter, not a close."
}
```
