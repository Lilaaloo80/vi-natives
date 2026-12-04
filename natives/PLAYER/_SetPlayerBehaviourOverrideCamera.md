---
ns: PLAYER
aliases: ["_SET_PLAYER_BEHAVIOUR_OVERRIDE_CAMERA_THIS_FRAME"]
confidence: rage.tools estimate low
---
## _SET_PLAYER_BEHAVIOUR_OVERRIDE_CAMERA

```c
// 0x6BE770A989A03770
void _SET_PLAYER_BEHAVIOUR_OVERRIDE_CAMERA();
```

## Research
```json
{
 "rva": "0x04507C30",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: same record byte +5 |= 0x04 (persistent until 0xCC6B clears it, so no THIS_FRAME); called when a script cam starts in a vehicle, right before 0x54A7(mask,1). Sorts ..OVERRIDE_BIT < x < ..OVERRIDE_FLAGS."
}
```
