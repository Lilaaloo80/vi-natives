---
ns: TASK
aliases: ["_0xDDA4BF37298E2A5D", "_CAN_SET_DRIVE_TASK_TARGET_COORD"]
confidence: rage.tools iter1-medium
---
## _IS_DRIVE_TASK_READY_FOR_TARGET_COORD

```c
// 0xDDA4BF37298E2A5D
BOOL _IS_DRIVE_TASK_READY_FOR_TARGET_COORD(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044C0190",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "0x044C0190->0x044f4420: vehicle task 0x1DD (_TASK_VEHICLE_PICK_UP_PED) in state 6 (+0xd0&0x1fc0000==0x180000) with +0x320 bit 0 clear; story000 calls _SET_DRIVE_TASK_TARGET_COORD when true. Renamed from _CAN_* to IS_* to fit HAS_STREAMED..IS_MOVE_BLEND_RATIO_RUNNING."
}
```
