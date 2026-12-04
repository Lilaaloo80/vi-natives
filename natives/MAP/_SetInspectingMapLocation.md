---
ns: MAP
aliases: ["_SET_INTEREST_POINT_VISITED", "_SET_INTERFACE_CURRENT_PAGE_VISITED"]
confidence: rage.tools estimate low
---
## _SET_INSPECTING_MAP_LOCATION

```c
// 0xDB556AD884F1EAA1
void _SET_INSPECTING_MAP_LOCATION(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03E908E0",
 "calls": 5,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: while visit tracking (1498f8088, set by 0xCB69) is on and the location stack is non-empty, a rising edge adds the root location id to the visited set 1498f8090 and keeps it in 1498f808c; gamemodes map UI; sorts before 0x17F3"
}
```
