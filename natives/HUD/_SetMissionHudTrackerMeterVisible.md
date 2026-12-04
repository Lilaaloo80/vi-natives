---
ns: HUD
confidence: rage.tools iter2-medium
---
## _SET_MISSION_HUD_TRACKER_METER_VISIBLE

```c
// 0x59C0A44CFA888289
void _SET_MISSION_HUD_TRACKER_METER_VISIBLE(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044CE010",
 "calls": 23,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Gated mission HUD model setter, bool +0x193; scripts pass (level>0) where level 0..3 goes to 2BD6, cleared on HUD reset with prompt flag. 23 calls. Order after TIMER_DURATION, before TRACKER_NUMBER."
}
```
