---
ns: PLAYER
aliases: ["_ENABLE_GAMEPLAY_FEATURES"]
confidence: rage.tools iter2-medium
---
## _ENABLE_FIGHT_ACTION_FLAGS

```c
// 0x20C9AE54C0C7B553
void _ENABLE_FIGHT_ACTION_FLAGS(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BC9AB0",
 "calls": 9,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Local player melee component: dirty bits 10 on/9 off, ORs flags&0xff into +0x10868 obj +0xC; inverse twin of _DISABLE_FIGHT_ACTION_FLAGS; script passes 182 entering action mode beside _SET_PED_MELEE_TARGET_RANGE; noun inferred"
}
```
