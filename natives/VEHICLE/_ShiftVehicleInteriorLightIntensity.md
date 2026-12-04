---
ns: VEHICLE
aliases: ["SKIP_TIME_IN_PLAYBACK_RECORDED_VEHICLE", "_SHAKE_VEHICLE", "_SHOW_VEHICLE_DOME_LIGHT_INTENSITY"]
confidence: rage.tools estimate low
---
## _SHIFT_VEHICLE_INTERIOR_LIGHT_INTENSITY

```c
// 0xAB0EAE71BC5183FC
void _SHIFT_VEHICLE_INTERIOR_LIGHT_INTENSITY(Vehicle p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A95500",
 "calls": 7,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: draw ext +0x678 = 0..1, effective +0x64 = max(v,+0x67c), marks dirty; 0.7/0 beside SET_VEHICLE_INTERIORLIGHT. Show sorted after Should and 0x77C9; verb placeholder fitting ShieldVehicleProofs<x<ShiftWeapon."
}
```
