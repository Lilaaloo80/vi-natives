---
ns: HUD
aliases: ["_SET_VOICE_POSITION_OVERRIDE"]
confidence: rage.tools iter2-medium
---
## _SET_WORLD_OBJECTIVE_MARKER

```c
// 0x77105413AE30A73F
void _SET_WORLD_OBJECTIVE_MARKER(Hash p0, Hash p1, Hash p2, Vector3 p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x04BF9750",
 "calls": 4,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "frees and recreates singletons 14aa553a0/98/90 from a hash lookup and the position, using blip_style_objective and script_objective; clubmeet calls it with fixed coords beside UILOG objectives. Window after _SET_USE_NULL_CONV_PED_FOR_VOICE"
}
```
