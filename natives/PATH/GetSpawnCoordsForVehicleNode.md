---
ns: PATH
aliases: ["_GET_SPAWN_DATA_FOR_ROAD_NODE", "_GET_SPAWN_COORDS_FOR_VEHICLE_NODE"]
confidence: rage.tools iter1-official
---
## GET_SPAWN_COORDS_FOR_VEHICLE_NODE

```c
// 0xA4747B395C86E46E
void GET_SPAWN_COORDS_FOR_VEHICLE_NODE(int p0, Vector3 p1, Vector3* p2, float* p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x0445F450",
 "calls": 5,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "0x0445F450->0x04483090->0x1435ec400 validates node in CPathFind 0x14a9e88c0, finds link toward Vector3, outputs offset spawn pos and atan2f*57.2958 deg heading (5/0, packed Vector3). Matches GTA5 official PATH::GET_SPAWN_COORDS_FOR_VEHICLE_NODE; shared.cs:442603. [RDR2 same native: _GET_SPAWN_DATA_FOR_ROAD_NODE] [RDR2 "
}
```
