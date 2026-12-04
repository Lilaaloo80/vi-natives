---
ns: MISC
confidence: rage.tools estimate low
---
## _CAN_RESERVE_SCRIPT_ENTITIES

```c
// 0xC5764EFA71F1EF0D
BOOL _CAN_RESERVE_SCRIPT_ENTITIES(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044FCCE0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: count + pending async-create map count ([0x14a922f10]+0x64, also used by _CREATE_VEHICLE_FROM_SETUP_ASYNC) + counter 0x14a4aca50 < 101; worldevents calls it before allocating count entries. Twin of 0x1F6B (+1 form). Sorts CanPlayer..<x<Cancel.."
}
```
