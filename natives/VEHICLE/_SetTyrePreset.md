---
ns: VEHICLE
aliases: ["_SET_TYRE_LOCK_STATE", "_SET_TYRE_TRACTION_MODE"]
confidence: rage.tools estimate low
---
## _SET_TYRE_PRESET

```c
// 0x26C8AB6462ED073B
void _SET_TYRE_PRESET(Vehicle p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A91850",
 "calls": 9,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: (vehicle, -1..3): wheels comp +0x154 = joaat from a per-model table (3 archetypes, 0 for -1), then refreshes every wheel and axle; scripts pass 3 beside SET_CAN_ADJUST_GROUND_CLEARANCE; window SET_TRAIN_WAIT_TIME..SET_UNLOCKED"
}
```
