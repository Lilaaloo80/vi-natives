---
ns: TASK
aliases: ["_RESET_ENTITY_TASK_STATE", "_REQUEST_TASK_MOVE_NETWORK_STATE_TRANSITION"]
confidence: rage.tools iter1-medium
---
## _REQUEST_TASK_INTERACTION_STATE_TRANSITION

```c
// 0x12066AC5987D965F
BOOL _REQUEST_TASK_INTERACTION_STATE_TRANSITION(Entity p0, Hash state, BOOL force);
```

## Parameters
* **p0**:
* **state**:
* **force**:

## Return value

## Research
```json
{
 "rva": "0x044C2470",
 "calls": 24,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "0x044C2470->0x044f1bb0: dynamic Entity (Ped/Veh/Obj) task 0xD via FUN_140e34740; looks up 32-bit state hash (Hash(\"exit\") or 0=next) in interaction mgr 0x14ab7f650, updates +0x450; 4/1 cells, NOT Ped+string REQUEST_TASK_MOVE_NETWORK_STATE_TRANSITION."
}
```
