---
ns: STATS
aliases: ["_STATUS_SET_ACTIVE", "_STATSTRACKER_SET_STATUS"]
confidence: rage.tools estimate low
---
## _STATSTRACKER_SET_WANTED_STATUS

```c
// 0xB42B7EB3D84B4BCD
void _STATSTRACKER_SET_WANTED_STATUS(Hash p0, BOOL p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04464E20",
 "calls": 16,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: accepts only 0xBD879435, 0x36797AA3 or 0 and posts (hash, enable&&hash) to the stats queue; third arg ignored. shared law UI calls (ctx,1,f_138 wanted level) beside _SET_ARREST_WARNING_ENABLED and (0,0,-1) to clear."
}
```
