---
ns: PLAYER
aliases: ["_GET_MINIGAME_ACTION_PROGRESS"]
confidence: rage.tools estimate low
---
## _GET_MINIGAME_INTERACTION_PROGRESS

```c
// 0x1B7E4CAC5E23FB0F
float _GET_MINIGAME_INTERACTION_PROGRESS(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04500630",
 "calls": 61,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: CPlayerAction of kind 6: +0x5F8 override, else +0x14 of one of four task components (0x6CA37987/0x79CC6B8C/0x4DB25B44/0x2BA70C4B), -1 if none; the kind-6 half of _GET_PLAYER_HOLD_PROGRESS. Scripts compare to 0.65."
}
```
