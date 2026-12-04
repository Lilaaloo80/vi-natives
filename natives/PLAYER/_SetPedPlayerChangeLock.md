---
ns: PLAYER
aliases: ["_SET_PED_FREEROAM_INTRO_FLAG"]
confidence: rage.tools estimate low
---
## _SET_PED_PLAYER_CHANGE_LOCK

```c
// 0xACD35AD2F75B0765
void _SET_PED_PLAYER_CHANGE_LOCK(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044C3A00",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: writes bool to byte +0xD0 of the player singleton that _CHANGE_PLAYER_TO_PED uses; one call in hangoutpartnerfreeroamintro after placing the partner ped. Sorts _SET_PED_ITEM_INTERACTION_OVERRIDE < x < _SET_PED_SIDE_AIM_DIRECTION."
}
```
