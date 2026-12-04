---
ns: VEHICLE
aliases: ["_SET_TRAILER_HITCH_ENABLED", "_SET_SUPPRESS_TRAILER_HITCHING"]
confidence: rage.tools estimate low
---
## _SET_SUPPRESS_VEHICLE_INTERACTIONS

```c
// 0x9FD6C1648663E139
void _SET_SUPPRESS_VEHICLE_INTERACTIONS(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04A914B0",
 "calls": 15,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: stores byte 14a49ec90; its two readers (140874930, 143867fc0) skip posting entries of an entity list +0x114/+0x118 to the player-action library 14a9b3e18 when set. Heist script sets 1/0 beside SET_VEHICLE_DISABLE_TOWING."
}
```
