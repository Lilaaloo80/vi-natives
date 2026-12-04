---
ns: PLAYER
aliases: ["_SET_RUN_SPRINT_MULTIPLIERS_FOR_PLAYER"]
confidence: rage.tools estimate low
---
## _SET_SNEAK_NOISE_MULTIPLIERS

```c
// 0xF876C0378780331F
void _SET_SNEAK_NOISE_MULTIPLIERS(Player p0, float p1, float p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x045089A0",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: player-info +0x10c8 object +0x1464/+0x1468 = the floats; reset to -1 by 0xEE16. bankheistsetup sets (2.0,1.5) beside 0x3AF1 radius 40 (+0x1460). Noun shared with 0x3AF1, guessed."
}
```
