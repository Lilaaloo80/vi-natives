---
ns: MISC
confidence: rage.tools iter2-medium
---
## _SET_ELEVATOR_USED_BY_SCRIPT

```c
// 0x82A28379F1D6C35F
void _SET_ELEVATOR_USED_BY_SCRIPT(int p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C1A710",
 "calls": 8,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Sets byte1 of the elevator override record; engine use checks then refuse (error 0x211, ahead of the byte2 player-control check 0x210). Scripts pass (_FIND_ELEVATOR_AT_COORDS result,1) beside _DISABLE_PLAYER_CONTROL_OF_ELEVATOR, 0 on cleanup."
}
```
