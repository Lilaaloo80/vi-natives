---
ns: PLAYER
aliases: ["_NOTIFY_PLAYER_TELEPORTED"]
confidence: rage.tools estimate low
---
## _NOTIFY_LOCAL_PLAYER_OF_COORDS_AND_HEADING

```c
// 0xC8CDC967C4EE1412
void _NOTIFY_LOCAL_PLAYER_OF_COORDS_AND_HEADING(Vector3 p0, BOOL p1, float p2, int p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x045040E0",
 "calls": 11,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "LOW: local player ped component 0x13 (+0x2148) stores coords, a direction (heading wrapped to +-pi, or camera forward when the bool is set), side clamped to -1..1 and game time. Scripts pass player/fixed coords,1,0,-1 after transitions."
}
```
