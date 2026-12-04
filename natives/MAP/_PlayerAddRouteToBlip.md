---
ns: MAP
aliases: ["_PLAYER_MARK_WAYPOINT_TO_BLIP"]
confidence: rage.tools iter2-medium
---
## _PLAYER_ADD_ROUTE_TO_BLIP

```c
// 0x0CC0B6F6B3F609C7
void _PLAYER_ADD_ROUTE_TO_BLIP(int p0, Blip p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x045043D0",
 "calls": 6,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Builds a route target from the blip (registering its location if needed) on the local player's waypoint component; mode 0 adds via the _SET_NEW_WAYPOINT_AT_COORD core, mode 1 a typed route 0x188B8279. story000 falls back to 0x6D02 with coords."
}
```
