---
ns: STREAMING
aliases: ["_CLEAR_HANDOFF_FLAG_D"]
confidence: rage.tools iter2-medium
---
## _CLEAR_HALT_PAN

```c
// 0x444D4E68C11F28C9
void _CLEAR_HALT_PAN();
```

## Research
```json
{
 "rva": "0x0445CC70",
 "calls": 6,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "Long switch active: clears flag 0x20 of 1476d4a90, mapped from script flag 4 (PAUSE_BEFORE_PAN) and blocking entry to pan states 9/10 (V ALLOW_PLAYER_SWITCH_PAN); called when GET_PLAYER_SWITCH_TYPE()==1 and before _CLEAR_HALT_DESCENT"
}
```
