---
ns: HUD
confidence: rage.tools estimate low
---
## _SET_MISSION_HUD_TRACKER_RANGE

```c
// 0x3588A5F8928F688C
void _SET_MISSION_HUD_TRACKER_RANGE(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044CE150",
 "calls": 9,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: gated mission HUD model setter, int +0x16c; called right after 2BD6 signal level with p0.f_40/f_4C in other tracker modes (sibling of TRACKER_NUMBER). Order PROMPT_VISIBLE<x<SIGNAL_LEVEL."
}
```
