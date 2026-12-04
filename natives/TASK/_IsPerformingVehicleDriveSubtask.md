---
ns: TASK
aliases: ["_IS_PICKUP_TASK_WAITING_FOR_PED", "_IS_PERFORMING_VEHICLE_TASK_PAIR"]
confidence: rage.tools iter1-medium
---
## _IS_PERFORMING_VEHICLE_DRIVE_SUBTASK

```c
// 0xE78CFDF3E21262AF
BOOL _IS_PERFORMING_VEHICLE_DRIVE_SUBTASK(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A894D0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "0x04A894D0->0x04aa7e60: vehicle task comp 0x2c (0x144fe39f0) checks primary tree +0x78 drive task 0x1dd state 5|7 ((+0xd0&0x1f40000)==0x140000) AND secondary tree +0x90 subtask 0x22c; story000 aborts 0x1dd after 20s. Window IS_PED_WEAPON_READY_TO_SHOOT..IS_POINT_IN_VOLUME."
}
```
