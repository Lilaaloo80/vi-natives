---
ns: HUD
confidence: rage.tools estimate low
---
## _SET_MISSION_HUD_PRIMARY_DISTANCE_VISIBLE

```c
// 0x857775369522F3A0
void _SET_MISSION_HUD_PRIMARY_DISTANCE_VISIBLE(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044CDD90",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: gated mission HUD model setter, bool +0x1a1; set 1 when tracked block has nonzero float and count>0, 0 on teardown with tracker flags. Run order between PRIMARY_COUNTDOWN and PRIMARY_LIST_A."
}
```
