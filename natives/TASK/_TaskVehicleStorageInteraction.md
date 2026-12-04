---
ns: TASK
aliases: ["_TASK_VEHICLE_SEAT", "_TASK_VEHICLE_SYNC_INTERACTION"]
confidence: rage.tools iter1-medium
---
## _TASK_VEHICLE_STORAGE_INTERACTION

```c
// 0x485347F7F7732E64
BOOL _TASK_VEHICLE_STORAGE_INTERACTION(Ped p0, Any* data);
```

## Parameters
* **p0**:
* **data**:

## Return value

## Research
```json
{
 "rva": "0x044CA2C0",
 "calls": 16,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "0x044CA2C0->FUN_1444d64c0 resolves target entity(params+0x10) and optional item entity(params+0x44), builds SCRIPT_TASK_ENTITY_INTERACTION(0x31) via FUN_1444d5d90/60b0; scripts call between trunk open(0xF047) and boot close(0x36B0,5,0); fits (VEHICLE_PARK..VEHICLE_TEMP_ACTION)."
}
```
