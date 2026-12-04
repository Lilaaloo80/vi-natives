---
ns: TASK
aliases: ["_TASK_VEHICLE_USE_INVENTORY_ITEM"]
confidence: rage.tools iter2-medium
---
## _TASK_VEHICLE_TRANSFER_INVENTORY_ITEM

```c
// 0x26DCE7A7FFB4EFE4
BOOL _TASK_VEHICLE_TRANSFER_INVENTORY_ITEM(Ped p0, Any* p1, int p2, Any* p3, Any* p4);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:

## Return value

## Research
```json
{
 "rva": "0x044CA490",
 "calls": 2,
 "arg_cells": 6,
 "return_cells": 1,
 "evidence": "Removes the guid item from the inventory id (remover 141794cb0, flag 1), transfers it, then builds the vehicle storage interaction task; script else-branch calls _TASK_VEHICLE_STORAGE_INTERACTION on the same struct. Window TEMP_ACTION..WALK_AWAY"
}
```
