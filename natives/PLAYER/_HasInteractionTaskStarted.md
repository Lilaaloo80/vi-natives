---
ns: PLAYER
aliases: ["_HAS_PLAYER_ACTION_TASK_STARTED"]
confidence: rage.tools estimate low
---
## _HAS_INTERACTION_TASK_STARTED

```c
// 0x28C9D763666638E0
BOOL _HAS_INTERACTION_TASK_STARTED(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x045026D0",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: resolves the class-0xD5CBB7E8 interaction, its ped +0x1f0, task +0xc40 of class 0x5F392DD0; true when that task's phase +0x24 > 0. Penthouse polls it per actor. Window GET_WANTED_LEVEL_RADIUS..IS_PLAYER_CONTROL_ON; rva after _HAS_ENTITY_OBJECT_JOINT."
}
```
