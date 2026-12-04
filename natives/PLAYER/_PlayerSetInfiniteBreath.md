---
ns: PLAYER
aliases: ["_PLAYER_SET_DECISION_MAKER_FLAG"]
confidence: rage.tools estimate low
---
## _PLAYER_SET_INFINITE_BREATH

```c
// 0xF646A4510EBC893F
void _PLAYER_SET_INFINITE_BREATH(Player p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04504580",
 "calls": 6,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: bool to byte +0x5f24 of player ped component 0x1a, the block whose +0x5f14 breath value _PLAYER_SET_BREATH_PERCENT_REMAINING writes; coastguardraid sets 1 in water phases, 0 for both players at cleanup. Sorts after that sibling."
}
```
