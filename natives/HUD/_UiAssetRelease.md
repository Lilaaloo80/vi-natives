---
ns: HUD
aliases: ["_RELEASE_UI_VIDEO"]
confidence: rage.tools iter2-medium
---
## _UI_ASSET_RELEASE

```c
// 0xD4B70328274D099E
void _UI_ASSET_RELEASE(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044CD250",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Same UI asset map 1422d3380: removes the calling thread's (+0x348) ref on the hash entry and frees it when unreferenced; scripts call it in cleanup for the hash requested with 0x1F7F. Release twin of _EVENTS_UI_LOAD_ASSET; sorts before _UI_CREDITS_RELEASE."
}
```
