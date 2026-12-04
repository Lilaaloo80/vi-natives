---
ns: VEHICLE
confidence: rage.tools exe-ghidra-medium
---
## _SET_VEHICLE_DEFORMATION_SCALE

```c
// 0x900563B76B45FEF7
void _SET_VEHICLE_DEFORMATION_SCALE(Vehicle p0, float scale);
```

## Parameters
* **p0**:
* **scale**:

## Research
```json
{
 "rva": "0x04A92890",
 "calls": 97,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Damage component 0x1 settings float +0x284 = value via the SET_VEHICLE_DAMAGE_SCALES setter (which re-applies deformation when +0x284 changes); 1.0 restores, 5/8/10 in races beside SET_VEHICLE_STRONG"
}
```
