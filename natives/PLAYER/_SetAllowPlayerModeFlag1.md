---
ns: PLAYER
confidence: rage.tools estimate low
---
## _SET_ALLOW_PLAYER_MODE_FLAG_1

```c
// 0xC77B034AD5AFFB48
void _SET_ALLOW_PLAYER_MODE_FLAG_1(Player p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C12460",
 "calls": 9,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: same +0x1068 component flag word, bit 1 = toggle; set with 0x9E14 in func_4D2776, cleared in the reset loop; last of the four in executable order before _SET_ANIMPOSTFX_*. Bit meaning unknown."
}
```
