---
ns: POPULATION
aliases: ["_RESET_PLAYER_TRACKED_ENTITIES"]
confidence: rage.tools estimate low
---
## _RESET_SCRIPT_AVOIDANCE_RESTRICTIONS

```c
// 0x5BAF165C48306867
void _RESET_SCRIPT_AVOIDANCE_RESTRICTIONS();
```

## Research
```json
{
 "rva": "0x03E8F970",
 "calls": 4,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: clears every 0x10-byte entity ref of the list at *(0x14a9ec5b0+0x18), zeroes its count, removes two ambient avoidance restrictions (SharedBy3_RemoveAmbientAvoidanceRestriction) and zeroes 0x149276c7c. Called on respawn after death/arrest."
}
```
