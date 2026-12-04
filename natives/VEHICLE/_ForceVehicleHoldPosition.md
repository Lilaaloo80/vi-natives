---
ns: VEHICLE
aliases: ["_FREEZE_VEHICLE_IN_PLACE"]
confidence: rage.tools estimate low
---
## _FORCE_VEHICLE_HOLD_POSITION

```c
// 0xDC987046E61C3B9E
void _FORCE_VEHICLE_HOLD_POSITION(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A81900",
 "calls": 7,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: boat-mission component bit 1 of +0x7e9 (clears +0x7e8 bit 3 when on); set with _SET_ANCHOR_DRIFT_DISTANCE 0 when parking, cleared after VEHICLE_WAYPOINT_PLAYBACK_RESUME. Sorts EngineStayOn<x<0x9057."
}
```
