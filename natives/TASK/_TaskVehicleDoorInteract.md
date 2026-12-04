---
ns: TASK
confidence: rage.tools iter1-medium
---
## _TASK_VEHICLE_DOOR_INTERACT

```c
// 0x36B0DA5231CFE40B
BOOL _TASK_VEHICLE_DOOR_INTERACT(Entity p0, Any* target, int doorIndex, BOOL open);
```

## Parameters
* **p0**:
* **target**:
* **doorIndex**:
* **open**:

## Return value

## Research
```json
{
 "rva": "0x044C9020",
 "calls": 14,
 "arg_cells": 5,
 "return_cells": 1,
 "evidence": "0x044C9020->0x044dab90: ScriptTaskTypes[0x31] SCRIPT_TASK_ENTITY_INTERACTION on vehicle door/boot (0x6BDEFB0C=boot_lock); ped(type 3)+vehicle target+doorIndex+open bool (mode 2-open, lock check when open=1); sorts CHASE..DRIVE_TO_COORD."
}
```
