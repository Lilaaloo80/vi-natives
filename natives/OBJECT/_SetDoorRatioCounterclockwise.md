---
ns: OBJECT
aliases: ["_SET_DOOR_TARGET_RATIO", "_SET_DOOR_RATIO_TOWARDS_PLAYER"]
confidence: rage.tools iter1-medium
---
## _SET_DOOR_RATIO_COUNTERCLOCKWISE

```c
// 0x63A4C87D28A78ABD
void _SET_DOOR_RATIO_COUNTERCLOCKWISE(Any p0, float p1, BOOL p2, int p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x03CD6F80",
 "calls": 82,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "0x03CD6F80->0x143cddf90 sets door target ratio with mode byte 3 and calls door helper vfunc +0xb0 (no player coords read), matching _START_DOOR_SWING_COUNTERCLOCKWISE (vfunc +0xb0, script switch case 1). Not towards-player; sorts between Clockwise and TowardsPosition."
}
```
