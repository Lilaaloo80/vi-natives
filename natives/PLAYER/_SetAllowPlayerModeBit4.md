---
ns: PLAYER
confidence: rage.tools estimate low
---
## _SET_ALLOW_PLAYER_MODE_BIT_4

```c
// 0x9E147BC5472B7FB4
void _SET_ALLOW_PLAYER_MODE_BIT_4(Player p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C12410",
 "calls": 9,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: same +0x1068 component flag word, bit 4 = toggle; set to 1 with 0xC77B when peds ignore the player's crimes, cleared in the reset loop. Bit meaning unknown."
}
```
