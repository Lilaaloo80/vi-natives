---
ns: PED
aliases: ["_SET_ESCALATION_LEVEL_FOR_PED"]
confidence: rage.tools estimate low
---
## _SET_ENEMY_ALERT_LEVEL

```c
// 0x42048AA32DF5BD8A
void _SET_ENEMY_ALERT_LEVEL(Ped p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BD6BF0",
 "calls": 9,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: writes int +0x16C of perception comp 0x40 (profile slots +0x158..0x168, tension +0x174..0x17C); sibling 0x9BA0 writes +0x170; scripts pass 1 or 3 beside _SET_PED_PERCEPTION_PROFILE; noun guessed"
}
```
