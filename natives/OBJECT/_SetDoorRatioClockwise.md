---
ns: OBJECT
aliases: ["_SET_DOOR_TARGET_OPEN_RATIO", "_SET_DOOR_RATIO_AWAY_FROM_PLAYER"]
confidence: rage.tools iter1-medium
---
## _SET_DOOR_RATIO_CLOCKWISE

```c
// 0x74747C1F19CCFE39
void _SET_DOOR_RATIO_CLOCKWISE(Any p0, float p1, BOOL p2, int p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x03CD6F20",
 "calls": 135,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "0x03CD6F20->0x145be71a0 sets door target ratio with mode byte 4 and calls door helper vfunc +0xa8 (no player coords read), matching _START_DOOR_SWING_CLOCKWISE (vfunc +0xa8, script switch case 2). Not away-from-player; sorts between AwayFromPosition and Counterclockwise."
}
```
