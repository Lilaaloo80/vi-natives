---
ns: PLAYER
aliases: ["_DISABLE_GAMEPLAY_FEATURES"]
confidence: rage.tools iter2-medium
---
## _DISABLE_FIGHT_ACTION_FLAGS

```c
// 0xEF835089D65467A5
void _DISABLE_FIGHT_ACTION_FLAGS(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BC9550",
 "calls": 12,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Local player melee component (as _SET_PED_BRAWLING_STYLE): dirty bits 9 on/10 off, clears flags&0xff in +0x10868 obj +0xC; exact inverse of 0x20C9; scripts pass 182 when leaving action mode, 32/48; noun inferred"
}
```
