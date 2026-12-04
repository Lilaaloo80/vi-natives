---
ns: MISC
aliases: ["_SET_WANTED_ACTION_ENABLED", "_SET_USE_ISLAND_MAP"]
confidence: rage.tools iter1-medium
---
## _SET_USE_RESPAWN_FLAG

```c
// 0xD68498E65D4DEE16
void _SET_USE_RESPAWN_FLAG(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03E91810",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "0x03E91810->0x05EFF090 writes global byte 0x146c6994c=(toggle!=0). Only caller shared.cs func_232B06 clears it in state 1 of player respawn state machine (arrest/death/manual/initial). No HUD/island-map link; not SET_USE_ISLAND_MAP. Window SET_TIME_SCALE..SET_WEATHER_TYPE."
}
```
