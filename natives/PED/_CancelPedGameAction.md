---
ns: PED
aliases: ["_CANCEL_PED_ACTIONS", "_CLEANUP_ACTIVITY_PED_STATE"]
confidence: rage.tools iter2-medium
---
## _CANCEL_PED_GAME_ACTION

```c
// 0xEFD6DB54B79843AA
void _CANCEL_PED_GAME_ACTION(Ped p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04A7F7B0",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Ped comp 0x20043: resets +0x1470/+0x14C0 and frees the +0x1518 request, the fields _REQUEST_PED_GAME_ACTION_AT_COORD writes; script calls it on the player just before that request. Window CAN_USE_WEAPON_ON_PARACHUTE..CLEAR_LAST_DRIVEN_VEHICLE."
}
```
