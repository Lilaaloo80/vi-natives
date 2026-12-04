---
ns: GRAPHICS
aliases: ["_SET_SCREEN_ENABLED_ON_MAP_ENTITY"]
confidence: rage.tools iter1-medium
---
## _SKIP_DEFAULT_RENDER_TARGET_ON_MAP_ENTITY

```c
// 0xBF35B4D438C3A2A1
void _SKIP_DEFAULT_RENDER_TARGET_ON_MAP_ENTITY(int p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C16CD0",
 "calls": 11,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x03C16CD0->143c23250 resolves mapEntity handle then writes BOOL at +0x14 in render-target table 147661280 under lock 147663cc0 (same as 0x86F7); stuntpromoterlaunchparty passes 0 after PLAY_BINK_MOVIE/_UPDATE_BINK_MOVIE_ON_MAP_ENTITY; sorts < START_ENTITY_FIRE."
}
```
