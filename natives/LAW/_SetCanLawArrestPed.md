---
ns: LAW
confidence: rage.tools estimate low
---
## _SET_CAN_LAW_ARREST_PED

```c
// 0x3F4D07D3293F5738
void _SET_CAN_LAW_ARREST_PED(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03E901C0",
 "calls": 26,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: stores !toggle in bit 5 of ped law component +0x10 (a cannot-flag). Heists set 0 on player/allies with SET_POLICE_IGNORE_PLAYER and _SET_WANTED_ACTION_INHIBITED_BY_SCRIPT; copscatter sets 1. Tight window SET_ANIM_FILTER..SET_CLOUD_SETTINGS_OVERRIDE."
}
```
