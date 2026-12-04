---
ns: HUD
aliases: ["OPEN_REPORTUGC_MENU", "_RELEASE_MISSION_HUD"]
confidence: rage.tools iter1-high
---
## _UI_DESTROY_MISSION_HUD

```c
// 0x450048896ACC781D
void _UI_DESTROY_MISSION_HUD();
```

## Research
```json
{
 "rva": "0x044CC2B0",
 "calls": 62,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "0x044CC2B0->FUN_1444d1790 closes active mission HUD DAT_149e24de0 (+0x1bc==1,+0x1b8==0) via FUN_1422f3700 on DAT_149e24da8 and resets +0x1b8=-1,+0x1bc=0; 62 calls right before _DATABINDING_UNREGISTER_OBJECT; sits in UI_* block right after _UI_CREATE_ITEM_SOURCE."
}
```
