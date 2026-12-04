---
ns: MAP
aliases: ["_PLAYER_MARK_WAYPOINT_TO_COORD"]
confidence: rage.tools iter2-medium
---
## _PLAYER_ADD_ROUTE_TO_COORD

```c
// 0x6D028598F91FEBEC
void _PLAYER_ADD_ROUTE_TO_COORD(int p0, Vector3 p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04504420",
 "calls": 9,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Coord twin of 0x0CC0: same waypoint component, target vtable 0x146625d80 with the coords, mode 0 via the _SET_NEW_WAYPOINT_AT_COORD core, mode 1 typed route 0x188B8279. Scripts call it with mode 0 when no blip is found."
}
```
