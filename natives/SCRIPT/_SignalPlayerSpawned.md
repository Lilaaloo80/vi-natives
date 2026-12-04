---
ns: SCRIPT
aliases: ["_SHUTDOWN_SPAWN_SCREEN", "_SIGNAL_WARP_COMPLETED"]
confidence: rage.tools iter2-medium
---
## _SIGNAL_PLAYER_SPAWNED

```c
// 0x098B4FCD5AC5BBC7
void _SIGNAL_PLAYER_SPAWNED();
```

## Research
```json
{
 "rva": "0x04462B80",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "Sets byte 0x14aa552d0=1, the flag _IS_PLAYER_SPAWNED returns, and removes the fixed category-3 fade hold 0x28dc4bea that _PROCESS_GAME_MODE_REQUEST adds; gamemodes calls it right after placing the player. Window SHUTDOWN_LOADING_SCREEN..SIMULATED_ROUTE_*."
}
```
