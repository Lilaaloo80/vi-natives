---
ns: VEHICLE
aliases: ["_DEFER_ENTITY_FRAGMENT_RESET", "_DEFER_ENTITY_RELEASE"]
confidence: rage.tools iter1-high
---
## _DEFER_SET_VEHICLE_ON_GROUND_PROPERLY

```c
// 0xC4E16243430F7907
void _DEFER_SET_VEHICLE_ON_GROUND_PROPERLY(Vehicle p0, BOOL p1, int p2, BOOL p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x03CD0070",
 "calls": 399,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "0x03CD0070->143ce3c50 queues {Vehicle,bool,int,bool} (0x1c stride) in 0x1492df9d8, flushed by 0x140f266a0 (0x80B before SET_VEHICLE_ON_GROUND_PROPERLY 0x140f26720, identical 5-cell sig). 399 calls (240x _TAG_GET_VEHICLE) after deferred teleport; fits CREATE_CAMERA..DESTROY_CAM."
}
```
