---
ns: TASK
confidence: rage.tools iter2-medium
---
## _GET_HOOKED_FISH_STATE

```c
// 0xC0DFB7B3685F237B
BOOL _GET_HOOKED_FISH_STATE(Ped p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x044BE730",
 "calls": 6,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Fishing task 0x1bb (same lookup as _GET_FISHING_REEL_INPUT): writes task +0x3cc to the out int and returns whether the task runs; only hightechfishing polls it. Sorts _GET_HOLD_TO_REEL_SETTING_ENABLED < x < GET_HUD_SCREEN_POSITION_*."
}
```
