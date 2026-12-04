---
ns: HUD
confidence: rage.tools estimate low
---
## _SET_MISSION_HUD_PROGRESS_VISIBLE

```c
// 0x5CDF5DE5F3CFF660
void _SET_MISSION_HUD_PROGRESS_VISIBLE(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044CDE80",
 "calls": 12,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: gated mission HUD model setter, bool +0x196; script mirror f_AE, cleared with tracker meter/prompt flags and SHOW_TIMER on reset. Run order LIST_B<x<REMAINING_COUNT."
}
```
