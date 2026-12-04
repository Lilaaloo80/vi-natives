---
ns: PED
aliases: ["_REQUEST_GAME_ACTION_AT_COORD", "_REQUEST_PED_GAME_ACTION_AT_COORD"]
confidence: rage.tools estimate low
---
## _REQUEST_SPORTS_PED_ACTION_AT_COORD

```c
// 0x4A65139BDC9381C0
void _REQUEST_SPORTS_PED_ACTION_AT_COORD(Ped p0, Vector3 p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04A8D5D0",
 "calls": 1,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "LOW: (ped,Vector3,int): sports ped component (getter shared with _SET_SPORTS_PED_DATA) -> 142daf210 resolves the current/int-indexed entry in manager 0x149dc62c0 and fills handle set +0x1470 at coords; called after _CLEANUP_ACTIVITY_PED_STATE"
}
```
