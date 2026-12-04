---
ns: HUD
confidence: rage.tools estimate low
---
## _SET_MISSION_HUD_TRACKER_NUMBER

```c
// 0x878D83ABCF43CA9F
void _SET_MISSION_HUD_TRACKER_NUMBER(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044CE060",
 "calls": 8,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: gated mission HUD model setter, int +0x170; called right after tracker signal level (2BD6) and meter flag with a switch value or p0.f_40. Order METER_VISIBLE<x<PICTURE_HASH."
}
```
