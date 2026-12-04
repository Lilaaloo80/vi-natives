---
ns: PED
aliases: ["_REMOVE_COMPANION_FROM_PED"]
confidence: rage.tools estimate low
---
## _REMOVE_FOLLOWER_FROM_PED

```c
// 0xF3043095112DFF9F
void _REMOVE_FOLLOWER_FROM_PED(Ped p0, Ped p1, BOOL p2, BOOL p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x04BD3DE0",
 "calls": 100,
 "arg_cells": 6,
 "return_cells": 0,
 "evidence": "LOW: inverse of 0xC753: needs one player ped, detaches the other from the player's Buddy component (1439a7210 with both bools) and updates group roles 0x2000E/0x20010; scripts call (player, ped,1,1) unless switch partner; window REMOVE_E..REMOVE_G"
}
```
