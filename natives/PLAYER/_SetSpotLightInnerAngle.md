---
ns: PLAYER
aliases: ["_SET_SPOT_LIGHT_INNER_CONE_ANGLE", "_SET_SPOTTING_CONE_INNER_ANGLE"]
confidence: rage.tools r1-medium
---
## _SET_SPOT_LIGHT_INNER_ANGLE

```c
// 0x58ED5B3D7759DB80
void _SET_SPOT_LIGHT_INNER_ANGLE(int player, float angle);
```

## Parameters
* **player**:
* **angle**:

## Research
```json
{
 "rva": "0x04508BC0",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Light record (manager +0x28, stride 0x90) +0x60 = radians*57.2958, dirty +0x81; the field _GET_SPOT_LIGHT_INNER_ANGLE reads back. Arg 0 is a light index, not a player. Renamed to the getter's noun; still sorts after B40 and before SetStory*."
}
```
