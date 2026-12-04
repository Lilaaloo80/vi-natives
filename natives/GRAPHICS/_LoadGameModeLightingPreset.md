---
ns: GRAPHICS
aliases: ["_LOAD_RENDER_PRESET"]
confidence: rage.tools estimate low
---
## _LOAD_GAME_MODE_LIGHTING_PRESET

```c
// 0xA23F519231AA0FDD
void _LOAD_GAME_MODE_LIGHTING_PRESET(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C0F530",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: (hash): maps 4 mode hashes (one is joaat 'hunter') to ids 0xEB..0xEE, else 0x2AA, finds that 0xC0 record in 14abcd238 and loads it into list 1499a3008, which 0x7FD1 clears; sits among _LAUNCH/_MARK_GAME_MODE natives."
}
```
