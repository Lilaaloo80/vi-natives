---
ns: TASK
aliases: ["_0xCB6DC38CD04024A4", "_DID_VEHICLE_REACH_DRIVE_TASK_TARGET"]
confidence: rage.tools iter1-medium
---
## _IS_DRIVE_TASK_TARGET_REACHED

```c
// 0xCB6DC38CD04024A4
BOOL _IS_DRIVE_TASK_TARGET_REACHED(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044C01F0",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "0x044C01F0->0x044f4380: vehicle task 0x1DD (same as 0xDDA4BF37298E2A5D) tested via 144a19d20 (state 5 or 7 finished/arrived check); story000 returns completion code 8 when true. Renamed from _DID_* to IS_* to fit HAS_STREAMED_TXD_LOADED..IS_MOVE_BLEND_RATIO_RUNNING."
}
```
