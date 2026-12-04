---
ns: HUD
aliases: ["_IS_MISSION_HUD_SECTION_VISIBLE"]
confidence: rage.tools iter1-medium
---
## _UI_IS_MISSION_HUD_TRACKER_PROMPT_VISIBLE

```c
// 0x606094A750936A9A
BOOL _UI_IS_MISSION_HUD_TRACKER_PROMPT_VISIBLE();
```

## Return value

## Research
```json
{
 "rva": "0x044CC400",
 "calls": 3,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "0x044CC400->FUN_1444d1650 reads mission HUD DAT_149e24de0 byte +0x192 under +0x1bc==1&&+0x1b8==0 gate (not a stub); exact getter of HUD::_SET_MISSION_HUD_TRACKER_PROMPT_VISIBLE (0xFACDF60F3AFA851B); 0x9EDAAB12.cs checks !this() before 0xFACD(1); sits in UI_IS_* block."
}
```
