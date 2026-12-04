---
ns: MISC
aliases: ["_SET_ELEVATOR_LOCKED"]
confidence: rage.tools estimate low
---
## _SET_ELEVATOR_INTERACTABLE_WHILE_DISABLED

```c
// 0xC40C9383829F8F61
void _SET_ELEVATOR_INTERACTABLE_WHILE_DISABLED(int p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C1A670",
 "calls": 13,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: sets byte0 of the elevator override record (map 0x149eddd70; byte1=_SET_ELEVATOR_USED_BY_SCRIPT, byte2=_DISABLE_PLAYER_CONTROL_OF_ELEVATOR). Consumer 142da1100 keeps floor buttons/doors interactable when the use check fails if byte0 set."
}
```
