---
ns: HUD
confidence: rage.tools iter2-medium
---
## _SET_MISSION_HUD_TRACKER_SIGNAL_LEVEL

```c
// 0x2BD60A8B614B9930
void _SET_MISSION_HUD_TRACKER_SIGNAL_LEVEL(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044CE1A0",
 "calls": 17,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Gated mission HUD model setter, int +0x188 and bool +0x194=(level!=0); scripts compute 0..3 level by switch then set meter visible (level>0) and number. Order RANGE<x<SUPPRESSED."
}
```
