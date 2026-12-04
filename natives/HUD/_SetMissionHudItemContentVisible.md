---
ns: HUD
aliases: ["_SET_MISSION_HUD_HELP_TEXT_VISIBLE", "_SET_MISSION_HUD_ITEM_COMPLETE"]
confidence: rage.tools estimate low
---
## _SET_MISSION_HUD_ITEM_CONTENT_VISIBLE

```c
// 0x07ADF76021B07857
void _SET_MISSION_HUD_ITEM_CONTENT_VISIBLE(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044CD5F0",
 "calls": 14,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: gated mission HUD model byte +0x19f with notify; set 1 after model f_48 (text or null plus ints f_54/f_60/f_68) is written, mirrored in f_40, cleared on tracker suppression and teardown. Visibility flag of an element; element guessed."
}
```
