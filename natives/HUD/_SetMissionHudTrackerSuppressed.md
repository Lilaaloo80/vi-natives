---
ns: HUD
confidence: rage.tools estimate low
---
## _SET_MISSION_HUD_TRACKER_SUPPRESSED

```c
// 0xE315A1D13DBC3C79
void _SET_MISSION_HUD_TRACKER_SUPPRESSED(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044CE1F0",
 "calls": 10,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: gated mission HUD model setter, bool +0x1a3; script mirror f_E8, setting it makes script push the inverse into ITEM_BLINK (E0C9). Order SIGNAL_LEVEL<x<SET_PAUSE_MAP_MESSAGE."
}
```
