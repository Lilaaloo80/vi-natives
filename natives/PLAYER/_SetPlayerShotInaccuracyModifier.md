---
ns: PLAYER
aliases: ["_SET_PLAYER_LOCAL_ACCURACY_FLOOR_MODIFIER"]
confidence: rage.tools iter2-medium
---
## _SET_PLAYER_SHOT_INACCURACY_MODIFIER

```c
// 0x04319582B1596E77
void _SET_PLAYER_SHOT_INACCURACY_MODIFIER(Player p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04508200",
 "calls": 5,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "player-info +0x1c0 = clamp(x,0,2); wheelchair escape lerps it 0..0.25 from sway and sets 0 while special ability is active. Window SET_PLAYER_PARACHUTE_SMOKE_TRAIL_COLOR..SET_PLAYER_SIMULATE_AIMING. [RDR2 same native: _SET_PLAYER_LOCAL_ACCURACY_FLOOR_MODIFIER] [RDR2 same native: _SET_PLAYER_LOCAL_ACCURACY_FLOOR_MODIFIE"
}
```
