---
ns: HUD
aliases: ["SET_MISSION_HUD_ICON"]
confidence: rage.tools estimate low
---
## _SET_MISSION_HUD_PAGE_INDEX

```c
// 0x5D7C108BC74F3DF9
void _SET_MISSION_HUD_PAGE_INDEX(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044CDCA0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: gated setter on mission HUD model 0x149e24de0 (+0x1bc==1,+0x1b8==0) writes int +0x17c, then databinding dirty. 1 call, mirrored f_9C. Run order OFFSET_FOR_BLIP<x<PHASE."
}
```
