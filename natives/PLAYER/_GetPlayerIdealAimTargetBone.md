---
ns: PLAYER
confidence: rage.tools iter2-medium
---
## _GET_PLAYER_IDEAL_AIM_TARGET_BONE

```c
// 0x71A21D7AE3FF7F6C
BOOL _GET_PLAYER_IDEAL_AIM_TARGET_BONE(Player p0, int* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04501260",
 "calls": 7,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "local player-info +0x10b0 weapon object (+0xf80 set): maps its targeting handle +0x1038 to a skeleton bone tag; nonzero -> out, true. Scripts call it beside 0x13EB while _IS_PED_AIMING. Sorts before 0x13EB (longer form first)."
}
```
