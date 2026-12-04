---
ns: HUD
confidence: rage.tools estimate low
---
## _SET_MISSION_HUD_PHASE

```c
// 0xA13EF22DF0391F39
void _SET_MISSION_HUD_PHASE(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044CDCF0",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: gated mission HUD model setter, int +0x180; script mirror f_A0 set from config int at init and on stage-change event. Run order PAGE_INDEX<x<PRIMARY_COUNTDOWN_VISIBLE."
}
```
