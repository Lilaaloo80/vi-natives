---
ns: VEHICLE
confidence: rage.tools iter1-medium
---
## _SET_LIGHTS_STATE

```c
// 0x322DBCF7D628E999
void _SET_LIGHTS_STATE(Vehicle p0, Hash p1, BOOL p2, int p3, int p4);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:

## Research
```json
{
 "rva": "0x04A90310",
 "calls": 132,
 "arg_cells": 6,
 "return_cells": 0,
 "evidence": "0x04A90310 (6/0): resolves Vehicle, clamps mode<=2, calls 0x144aa1570(..., explicit=1) -> lights comp 0x144e9dbe0 + 0x1419b8e40 (SET_VEHICLE_LIGHTS path) with explicit bool for lightHash. 132 calls toggle named lights (e.g. at night); not SET_HYDRAULIC_WHEEL_STATE."
}
```
