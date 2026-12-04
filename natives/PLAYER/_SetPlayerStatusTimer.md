---
ns: PLAYER
confidence: rage.tools estimate low
---
## _SET_PLAYER_STATUS_TIMER

```c
// 0x6880512C68E877A4
void _SET_PLAYER_STATUS_TIMER(Player p0, int p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x045084B0",
 "calls": 6,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: player info +0x10d8 object +0x18 = {mode, game timer + ms}; coastguardraid passes (player,3600000,0) when buddy mode ends and (p,0,0) at cleanup, introboatchase (p,6000,2). Noun unknown; window StaminaBoostActive..TargetabilityOfEntity"
}
```
