---
ns: HUD
confidence: rage.tools estimate low
---
## _SET_MISSION_HUD_PRIMARY_COUNTDOWN_VISIBLE

```c
// 0xAFF208DDC8B4C431
void _SET_MISSION_HUD_PRIMARY_COUNTDOWN_VISIBLE(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044CDD40",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: gated mission HUD model setter, bool +0x199; always set with _SET_MISSION_HUD_SHOW_TIMER (+0x195) in HUD mode cases 1..3. Run order PHASE<x<PRIMARY_DISTANCE_VISIBLE."
}
```
