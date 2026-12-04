---
ns: OBJECT
aliases: ["_SET_DOOR_RATIO_FROM_COORD", "_SET_DOOR_RATIO_AWAY_FROM_COORD"]
confidence: rage.tools iter1-medium
---
## _SET_DOOR_RATIO_AWAY_FROM_POSITION

```c
// 0x3A20BEF482A4EB87
void _SET_DOOR_RATIO_AWAY_FROM_POSITION(Any p0, float p1, BOOL p2, Vector3 p3, int p4);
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
 "rva": "0x03CD6EB0",
 "calls": 13,
 "arg_cells": 6,
 "return_cells": 0,
 "evidence": "0x03CD6EB0->0x142c181f0 sets door target ratio [-1,1] with mode 6 and Vector3 at +0xF4 (6/0), mirroring _START_DOOR_SWING_AWAY_FROM_POSITION (switch case 4) and pairing with _SET_DOOR_RATIO_TOWARDS_POSITION (mode 5, case 3); fits SET_COMBAT_FLOAT..SET_FAR_DRAW_VEHICLES."
}
```
