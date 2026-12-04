---
ns: PED
aliases: ["_IS_PED_AVAILABLE_FOR_CONVERSATION"]
confidence: rage.tools estimate low
---
## _IS_PED_ON_VEHICLE_AND_IDLE

```c
// 0xCDD971810F05C6DB
BOOL _IS_PED_ON_VEHICLE_AND_IDLE(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BFAAC0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: ped passes the in-vehicle check (140b436b0 mode 2) and runs none of engine tasks 0x93/0x85/0x24/0x9a/0x9e/0x9f/0x49; story000 moves to state 21 when true. lo_only window, subblocks interleave here (RESTART_SCRIPTED_CONVERSATION)"
}
```
