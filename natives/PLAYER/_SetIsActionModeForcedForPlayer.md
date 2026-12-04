---
ns: PLAYER
aliases: ["_SET_DISABLE_PLAYER_INTERACTIONS", "_SET_INTERACTION_LOCK_ON_ENABLED"]
confidence: rage.tools estimate low
---
## _SET_IS_ACTION_MODE_FORCED_FOR_PLAYER

```c
// 0x34F56E76DC3AA7C8
void _SET_IS_ACTION_MODE_FORCED_FOR_PLAYER(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x045063F0",
 "calls": 11,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: writes +0x415 of the player controller (0x14a9ec5b0+0x18) and sets/clears timed flag 14 on the local player ped; moneyescort toggles it in lockstep with SET_PED_USING_ACTION_MODE and config flag 535. Sorts SetInteractionFlag<x<SetIsSwitch."
}
```
