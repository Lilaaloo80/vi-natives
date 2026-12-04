---
ns: VEHICLE
aliases: ["_SET_FLYING_VEHICLE_WAYPOINT_OVERRIDE"]
confidence: rage.tools estimate low
---
## _SET_FLYING_VEHICLE_FACE_TARGET

```c
// 0x54D905CE96338FCF
void _SET_FLYING_VEHICLE_FACE_TARGET(Vehicle p0, BOOL p1, float p2, Vector3 p3, Entity p4, float p5, float p6);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:
* **p5**:
* **p6**:

## Research
```json
{
 "rva": "0x044C3170",
 "calls": 39,
 "arg_cells": 10,
 "return_cells": 0,
 "evidence": "LOW: heli only (+0xFA==5): driver flag bit21 and heli go-to task 0x1FF (_TASK_HELI_GO_TO_COORD; peers _SET_HELI_DESIRED_HEADING) +0x368 bit0 = toggle, +0x5F4 = clamp(1..10), wrapped heading +0x614, coord or entity target. Window span 2 forces SetFl*/SetFo*."
}
```
