---
ns: TASK
confidence: rage.tools estimate low
---
## _IS_IN_VEHICLE_ACTION_TASK

```c
// 0x850F4949D168964B
BOOL _IS_IN_VEHICLE_ACTION_TASK(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044C0010",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: vehicle intelligence +0x78 tree holds task 0x1F0 (unidentified); story ORs it with IS_VEHICLE_IN_BURNOUT for the player-driven vehicle before a speed < 0.25 test. Sorts after 0x28F0, inside HAS_STREAMED_TXD_LOADED..IS_MOVE_BLEND.."
}
```
