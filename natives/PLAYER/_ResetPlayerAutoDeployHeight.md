---
ns: PLAYER
aliases: ["_RESET_PLAYER_AIM_OVERRIDE"]
confidence: rage.tools estimate low
---
## _RESET_PLAYER_AUTO_DEPLOY_HEIGHT

```c
// 0x05A8BB5E53B65B80
void _RESET_PLAYER_AUTO_DEPLOY_HEIGHT(int player);
```

## Parameters
* **player**:

## Research
```json
{
 "rva": "0x04505B20",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: writes -1.0 to +0x146C of player +0x10C8 obj, the float 0xBFEC _SET_PARACHUTE_AUTO_DEPLOY_HEIGHT_FOR_PLAYER sets (600.0); both used by coastguardstealhelis. AIM had no twin. Fits ResetPlayerActive<x<ResetPlayerBehaviour; noun as guessed as setter's."
}
```
