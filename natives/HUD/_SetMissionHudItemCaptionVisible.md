---
ns: HUD
aliases: ["_SET_MISSION_HUD_HEADER_VISIBLE", "_SET_MISSION_HUD_ITEM_BLINK"]
confidence: rage.tools estimate low
---
## _SET_MISSION_HUD_ITEM_CAPTION_VISIBLE

```c
// 0xE0C9334B1869D755
void _SET_MISSION_HUD_ITEM_CAPTION_VISIBLE(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044CD5A0",
 "calls": 10,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: gated mission HUD model 149e24de0 byte +0x19e (+0x1bc==1, +0x1b8==0) with notify; scripts set 1 right after writing a localized text to model f_38, and all three of E0C9/A3F4/07AD go 0 when _SET_MISSION_HUD_TRACKER_SUPPRESSED(1)."
}
```
