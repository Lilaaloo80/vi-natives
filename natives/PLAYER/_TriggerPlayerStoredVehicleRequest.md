---
ns: PLAYER
aliases: ["_TRIGGER_SCRIPTED_REQUEST"]
confidence: rage.tools estimate low
---
## _TRIGGER_PLAYER_STORED_VEHICLE_REQUEST

```c
// 0x16C336425232BA14
BOOL _TRIGGER_PLAYER_STORED_VEHICLE_REQUEST(Any* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04509530",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: builds {int type, flag 1, two bytes} from the struct and runs 143d5dcb0 on the local player's current vehicle and comp +0x1088 (owner/stolen checks); type 3 stores the vehicle key in +0x130 read by 0x822C."
}
```
