---
ns: MISC
aliases: ["_SET_ALL_POLICE_DISPATCH_DISABLED"]
confidence: rage.tools estimate low
---
## _SET_ALL_PEDS_REACTIONS_BLOCKED

```c
// 0xDBAEABF8D0727603
void _SET_ALL_PEDS_REACTIONS_BLOCKED(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03E8FF70",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: writes 7 (all three bits) or 0 to int +0x148 of manager 14a02e2c8; only introprologue calls it (1 at setup beside _SET_VEHICLE_TYPES_SUPPRESSED, 0 at cleanup). What the 3 bits block is unread; window SET_ALL_PEDS_IGNORE..<x<SET_ALL_POLICE."
}
```
