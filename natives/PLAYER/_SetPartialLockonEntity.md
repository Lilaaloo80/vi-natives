---
ns: PLAYER
aliases: ["_SET_ENTITY_NOTICED_BY_PLAYER"]
confidence: rage.tools estimate low
---
## _SET_PARTIAL_LOCKON_ENTITY

```c
// 0x4D5F7DEC800379F1
void _SET_PARTIAL_LOCKON_ENTITY(Player p0, Entity p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04506ED0",
 "calls": 14,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: builds a focus/target descriptor (helpers shared with TASK_MELEE and _ADD_PLAYER_INTERACTIVE_FOCUS_*) and posts it, type 9, to the player ped; scripts call it once while interacting. Must sort SetParachute..SetPartner."
}
```
