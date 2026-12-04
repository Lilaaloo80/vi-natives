---
ns: GRAPHICS
aliases: ["_GET_ASPECT_RATIO", "_GET_SCREEN_ASPECT_RATIO"]
confidence: rage.tools iter1-official
---
## GET_SCREEN_ASPECT_RATIO

```c
// 0xF9F0FE6C20641BA6
float GET_SCREEN_ASPECT_RATIO();
```

## Return value

## Research
```json
{
 "rva": "0x03C0C510",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "0x03C0C510->0x03C2DD60: takes 0 args, returns (float)iRam1492d7924/(float)iRam1492d7928 (width/height). Exact match to official GTA V/Gen9 GRAPHICS::GET_SCREEN_ASPECT_RATIO float(), sorting immediately before GET_SCREEN_COORD_FROM_WORLD_COORD."
}
```
