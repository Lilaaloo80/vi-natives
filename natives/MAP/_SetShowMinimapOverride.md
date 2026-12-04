---
ns: MAP
confidence: rage.tools iter1-medium
---
## _SET_SHOW_MINIMAP_OVERRIDE

```c
// 0xA1EA197B49682366
void _SET_SHOW_MINIMAP_OVERRIDE(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044C3CF0",
 "calls": 4,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "0x044C3CF0->0x044ed850: sets *(byte*)(minimapMgr+0x488)=bool via SharedBy19_ResetMapZoom (beside +0x485/+0x486 pausemap overrides); scripts toggle 1/0 during scripted sequences; NOT HUD::SET_SOCIAL_CLUB_TOUR (string)."
}
```
