---
ns: HUD
confidence: rage.tools iter2-medium
---
## _SET_MISSION_HUD_TRACKER_PICTURE_HASH

```c
// 0xBE8B351153531D78
void _SET_MISSION_HUD_TRACKER_PICTURE_HASH(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044CE0B0",
 "calls": 4,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Gated mission HUD model setter, int +0x14c; scripts pass texture-like hash 0x32332D59 just before tracker signal level (2BD6). Order NUMBER<x<PROMPT_VISIBLE."
}
```
