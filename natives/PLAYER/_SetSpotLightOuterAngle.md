---
ns: PLAYER
aliases: ["_SET_SPOT_LIGHT_OUTER_CONE_ANGLE", "_SET_SPOTTING_CONE_OUTER_ANGLE"]
confidence: rage.tools r1-medium
---
## _SET_SPOT_LIGHT_OUTER_ANGLE

```c
// 0x7F915646B0FA53CA
void _SET_SPOT_LIGHT_OUTER_ANGLE(int player, float angle);
```

## Parameters
* **player**:
* **angle**:

## Research
```json
{
 "rva": "0x04508C10",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Light record +0x64 = radians*57.2958, dirty +0x80; read by _GET_SPOT_LIGHT_OUTER_ANGLE; gamemodes clamps it to at least the inner angle. Scripts pass 60 deg after 30 deg inner. Renamed to the twin getter's noun; order kept."
}
```
