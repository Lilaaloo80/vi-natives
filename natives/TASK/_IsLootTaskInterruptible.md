---
ns: TASK
aliases: ["_IS_MISSION_PED_READY", "_CAN_PED_BE_INTERRUPTED"]
confidence: rage.tools iter1-medium
---
## _IS_LOOT_TASK_INTERRUPTIBLE

```c
// 0xE990B8F8DBC86F4F
BOOL _IS_LOOT_TASK_INTERRUPTIBLE(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x044C0120",
 "calls": 5,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "0x044C0120->0x044f44a0: true when ped lacks task 0x16B, else checks subtask 0xD via 14134c740(sub,p1); dirtracermallrobbery tests (ped,1) before _STUFF_ROBBERY_ITEM_FOR_PED. Renamed from _CAN_* to IS_* to fit HAS_STREAMED_TXD_LOADED..IS_MOVE_BLEND_RATIO_RUNNING."
}
```
