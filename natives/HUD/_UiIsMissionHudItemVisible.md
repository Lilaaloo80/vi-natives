---
ns: HUD
aliases: ["_IS_MISSION_HUD_ITEM_VISIBLE"]
confidence: rage.tools iter1-medium
---
## _UI_IS_MISSION_HUD_ITEM_VISIBLE

```c
// 0x2500C6A2BC6DF401
BOOL _UI_IS_MISSION_HUD_ITEM_VISIBLE();
```

## Return value

## Research
```json
{
 "rva": "0x044CC3B0",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "0x044CC3B0->FUN_1444d1670 reads mission HUD DAT_149e24de0 byte +0x197 under +0x1bc==1&&+0x1b8==0 gate (not a stub); exact getter of HUD::_SET_MISSION_HUD_ITEM_VISIBLE (0xE7D98FE45D1F8AA9); basketballchallengedowntown.cs checks it before 0xE7D9(0); sits in UI_IS_* block."
}
```
