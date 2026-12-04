---
ns: PED
aliases: ["_REMOVE_CALLBACK_FROM_PED", "_REMOVE_GAME_EVENT_CALLBACK_FROM_PED"]
confidence: rage.tools estimate low
---
## _REMOVE_FROM_PED_BLACKBOARD_KEY_LISTENERS

```c
// 0x30F42CC01F24E325
void _REMOVE_FROM_PED_BLACKBOARD_KEY_LISTENERS(Ped p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BD3EA0",
 "calls": 27,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: ped blackboard component (+0x40) -> 141bed900 unregisters the handle returned by _ADD_LISTENER_TO_PED_BLACKBOARD_KEY; scripts pass the stored handles. Window RemoveFollowerFromPed<X<RemoveGroup forbids REMOVE_LISTENER_*."
}
```
