---
ns: PLAYER
aliases: ["_SET_GAMEPLAY_STATE_MODE"]
confidence: rage.tools estimate low
---
## _SET_GAMEPLAY_DEATH_ARREST_REASON

```c
// 0xDDB8A43E03C55389
void _SET_GAMEPLAY_DEATH_ARREST_REASON(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03E90730",
 "calls": 8,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: stores int in global 0x149df79e8; shared passes 1 before _SET_PLAYER_STATE_DEAD and 3/4 (4 when hash 'arrest') on arrest; noun must sort SetGamePaused..SetHandleOf, so SET_GAME_FAIL_* is excluded"
}
```
