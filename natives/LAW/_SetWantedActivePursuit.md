---
ns: LAW
aliases: ["_SET_WANTED_ACTION_LOCKED", "_SET_WANTED_PLAYER_SPOTTED"]
confidence: rage.tools estimate low
---
## _SET_WANTED_ACTIVE_PURSUIT

```c
// 0xF7A9FC33FE08B0FA
void _SET_WANTED_ACTIVE_PURSUIT(int p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03E91960",
 "calls": 6,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: on a type-1 incident sets bit 5 of +0xb272; set with _SET_WANTED_ESCAPE_TIME(-1) and REPORT_POLICE_SPOTTED_PLAYER, cleared with _RESET_WANTED_ESCAPE_TIME. Sorts after _SET_WANTED_ACTION_INHIBITED_* and before _SET_WANTED_ALERTED."
}
```
