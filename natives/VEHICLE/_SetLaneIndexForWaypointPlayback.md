---
ns: VEHICLE
confidence: rage.tools estimate low
---
## _SET_LANE_INDEX_FOR_WAYPOINT_PLAYBACK

```c
// 0xC4988093EB9C438F
void _SET_LANE_INDEX_FOR_WAYPOINT_PLAYBACK(Vehicle p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A90130",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: vehicle waypoint-playback task (helper shared with GET_VEHICLE_WAYPOINT_PROGRESS, _SET_DRIVING_WAYPOINT_*_OFFSET) +0x5CC = int; called with 0 beside 0x9C07(veh,0)/0xA802(veh,1). 'lane' a guess; window forces SetIs*..SetLe*."
}
```
