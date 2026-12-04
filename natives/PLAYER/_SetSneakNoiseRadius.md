---
ns: PLAYER
aliases: ["_SET_SEARCH_RADIUS_FOR_PLAYER"]
confidence: rage.tools estimate low
---
## _SET_SNEAK_NOISE_RADIUS

```c
// 0x3AF152C8B50EC629
void _SET_SNEAK_NOISE_RADIUS(Player p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04508A00",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: local player ped +0x10C8 object +0x1460 = float; bankheistsetup passes 40.0 beside _SET_SNEAK_NOISE_MULTIPLIERS (+0x1464/+0x1468, 2.0/1.5) and disabled ambient speech. Sorts after MULTIPLIERS; noun guessed."
}
```
