---
ns: HUD
confidence: rage.tools iter2-medium
---
## _SET_MISSION_HUD_OFFSET_FOR_BLIP

```c
// 0x5E846A0948D8F87E
BOOL _SET_MISSION_HUD_OFFSET_FOR_BLIP(Blip p0, Vector3 p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x044CDC40",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Blip from pool, must be this script's resource (type 0x10); writes the Vector3 into its +0xb0 object (resolved by the _SET_MISSION_HUD_SHOW_TIMER helper), returns TRUE. Scripts pass target - GET_BLIP_COORDS. Sits in the SET_MISSION_HUD_N..S block."
}
```
