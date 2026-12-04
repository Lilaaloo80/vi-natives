---
ns: PED
confidence: rage.tools estimate low
---
## _SHUN_PLAYER_FOR_TIME

```c
// 0xBCFB5D1318C82A0E
void _SHUN_PLAYER_FOR_TIME(Ped p0, Player p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04BDC020",
 "calls": 96,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "LOW: ped component 0x2b interaction table +0x4a8 (shared with _PED_SET_INTERACTED_WITH_PLAYER/_GET_PED_HAS_INTERACTED_WITH_PLAYER) sets expiry now+ms for interaction type 0x21 keyed by player, fires event; scripts pass 15000/60000 beside speech mutes."
}
```
