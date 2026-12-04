---
ns: HUD
confidence: rage.tools iter2-medium
---
## _SET_MISSION_HUD_TRACKER_PROMPT_VISIBLE

```c
// 0xFACDF60F3AFA851B
void _SET_MISSION_HUD_TRACKER_PROMPT_VISIBLE(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044CE100",
 "calls": 26,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Gated mission HUD model setter, bool +0x192, read back by peer _UI_IS_MISSION_HUD_TRACKER_PROMPT_VISIBLE; cleared after tracker block and on reset (26 calls). Order PICTURE_HASH<x<RANGE."
}
```
