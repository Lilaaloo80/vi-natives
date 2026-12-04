---
ns: MAP
confidence: rage.tools estimate low
---
## _GET_ALL_ZONES_OF_TYPE_AT_COORD

```c
// 0x5741C9BD35C97D02
void _GET_ALL_ZONES_OF_TYPE_AT_COORD(Vector3 p0, Hash p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04BCA550",
 "calls": 4,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "LOW: walks table 0x14a9ec5a8, matches type hash (+0x18 +0x70), point-in-shape vfunc +0x40, appends up to 0x400 ids to the script array; shared.cs calls it 4x with type hashes at a water point in front of the player. Window ..GET_APPROX_FLOOR_FOR_POINT."
}
```
