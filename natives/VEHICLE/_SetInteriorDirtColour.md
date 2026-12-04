---
ns: VEHICLE
aliases: ["_SET_INTERIOR_LIGHT_COLOUR", "_SET_INTERIOR_COLOUR"]
confidence: rage.tools estimate low
---
## _SET_INTERIOR_DIRT_COLOUR

```c
// 0xF572D40E6E37C972
void _SET_INTERIOR_DIRT_COLOUR(Vehicle p0, int p1, int p2, int p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x04A90010",
 "calls": 1,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "LOW: (veh, r,g,b <256) -> draw extension (vehicle+0x28) +0x154..+0x15c = c/255, marks dirty; next to the localized-dirt block +0x164 that _TRIGGER_LOCALIZED_DIRT_AT_COORD writes, called right before it. Sorts just before _SET_INTERIOR_DIRT_LEVEL."
}
```
