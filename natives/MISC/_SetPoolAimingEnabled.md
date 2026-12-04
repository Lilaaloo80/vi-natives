---
ns: MISC
confidence: rage.tools estimate low
---
## _SET_POOL_AIMING_ENABLED

```c
// 0x29D7CBBB791D763F
void _SET_POOL_AIMING_ENABLED(int p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03E91070",
 "calls": 4,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: finds the table in pool manager 0x149dc5d20 (shared with _SET_POOL_BALL_POSITION) and stores the bool at +0xbd0dc (constructor default 1). Pool script sets 1 when the turn starts, 0 after. Between SET_POLICE_IGNORE_PLAYER and _SET_POOL_BALL_POSITION."
}
```
