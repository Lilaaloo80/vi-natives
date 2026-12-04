---
ns: VEHICLE
aliases: ["_SET_VEHICLE_REACHABLE_BY_PLAYER"]
confidence: rage.tools estimate low
---
## _SET_VEHICLE_PARKED

```c
// 0xB38E458478468B1A
void _SET_VEHICLE_PARKED(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04508F50",
 "calls": 96,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: true gets/creates the vehicle's 0x30023 component and, unless the car lies in an ambient spawn group within 300 m, sets its bit 1 and records a slot index; false clears it. Heist scripts set 1 with door locks. Sorts SetTrackingSlot..<x<SetVehicleResponds."
}
```
