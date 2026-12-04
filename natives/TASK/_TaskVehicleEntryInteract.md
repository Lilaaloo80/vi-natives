---
ns: TASK
aliases: ["_TASK_VEHICLE_ENTER"]
confidence: rage.tools iter1-medium
---
## _TASK_VEHICLE_ENTRY_INTERACT

```c
// 0xF0472BBAAAD07D6D
BOOL _TASK_VEHICLE_ENTRY_INTERACT(Ped p0, Any* p1, int p2, BOOL p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Return value

## Research
```json
{
 "rva": "0x044C94B0",
 "calls": 32,
 "arg_cells": 5,
 "return_cells": 1,
 "evidence": "0x044C94B0->FUN_1444da000 resolves vehicle from params+0x10; compartment 1->9 (cargo, matches _SET_CARGO_COMPARTMENT_OPEN), 2->0xb, mode=2-open; ScriptTaskTypes[0x31]=SCRIPT_TASK_ENTITY_INTERACTION; scripts open(1,1)/close(1,0) around trunk tasks; span-1 window."
}
```
