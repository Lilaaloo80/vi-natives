---
ns: STREAMING
aliases: ["_CLEAR_HANDOFF_FLAG_C"]
confidence: rage.tools iter2-medium
---
## _CLEAR_HALT_OUTRO

```c
// 0xD40E14D34DE9A5BE
void _CLEAR_HALT_OUTRO();
```

## Research
```json
{
 "rva": "0x0445CC30",
 "calls": 8,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "Long switch active: clears flag 0x80 of 1476d4a90, mapped from script flag 8 (PAUSE_BEFORE_OUTRO) at switch start and gating exit of state 14 (V ALLOW_PLAYER_SWITCH_OUTRO); sorts between _CLEAR_HALT_MULTI_FIRSTPART and _PAN"
}
```
