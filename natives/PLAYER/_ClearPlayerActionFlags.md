---
ns: PLAYER
aliases: ["_CLEAR_ACTIVE_PLAYER_ACTIONS_BY_NAME"]
confidence: rage.tools estimate low
---
## _CLEAR_PLAYER_ACTION_FLAGS

```c
// 0xFCD4AB663A57F260
void _CLEAR_PLAYER_ACTION_FLAGS();
```

## Research
```json
{
 "rva": "0x044FD880",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: for each active player action in manager +0xB0 named 0x1A3D21D8 or 0xE7298C29 clears bits 0-1 of +0xBEC; gamemodes calls it as the else-branch of _CLEAR_PLAYER_ACTION_COUNTER. Subblock boundary, window not enforced."
}
```
