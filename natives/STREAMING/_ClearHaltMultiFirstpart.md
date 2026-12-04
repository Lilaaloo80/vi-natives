---
ns: STREAMING
aliases: ["_CLEAR_HANDOFF_FLAG_B"]
confidence: rage.tools iter2-medium
---
## _CLEAR_HALT_MULTI_FIRSTPART

```c
// 0x4820097651A478B6
void _CLEAR_HALT_MULTI_FIRSTPART();
```

## Research
```json
{
 "rva": "0x0445CBF0",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "Switch in progress and multi-switch manager 1476d4c38 active -> clears bit 0x2 of halt flags 1476d4c40 (bits 0x1/0x4 are its siblings); story000. Order _CLEAR_HALT_DESCENT < x < _CLEAR_HALT_OUTRO in CLEAR_FOCUS..CLEAR_HD_AREA."
}
```
