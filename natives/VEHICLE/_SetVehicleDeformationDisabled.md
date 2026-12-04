---
ns: VEHICLE
aliases: ["_SET_VEHICLE_DEFORMATION_ENABLED"]
confidence: rage.tools estimate low
---
## _SET_VEHICLE_DEFORMATION_DISABLED

```c
// 0xDD0FC4180A6C4582
void _SET_VEHICLE_DEFORMATION_DISABLED(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A92830",
 "calls": 25,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: true sets comp +0x584 bit1, clears deformation state (+0x288 bits, +0x54c) and re-registers part callbacks; scripts pass 0 before _SET_VEHICLE_DEFORMATION_SCALE(v,5.0) and !toggle of _SET_VEHICLE_DESTRUCTION_MODE."
}
```
