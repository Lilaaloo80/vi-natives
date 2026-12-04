---
ns: HUD
confidence: rage.tools estimate low
---
## _SET_MISSION_HUD_REMAINING_COUNT

```c
// 0xAC9301077972357B
void _SET_MISSION_HUD_REMAINING_COUNT(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044CDED0",
 "calls": 7,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: gated mission HUD model setter, int +0x178; script copies tracked block f_B0 then checks its float/count. Run order PROGRESS_VISIBLE<x<SHOW_TIMER."
}
```
