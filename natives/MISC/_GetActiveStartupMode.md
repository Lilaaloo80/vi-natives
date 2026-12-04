---
ns: MISC
confidence: rage.tools estimate low
---
## _GET_ACTIVE_STARTUP_MODE

```c
// 0x9083BA7FACB63D4C
int _GET_ACTIVE_STARTUP_MODE();
```

## Return value

## Research
```json
{
 "rva": "0x03CD09A0",
 "calls": 78,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: 0/1 -> 1413afbc0 reads flag byte 147453dbd: 1 if bit0 or bit2, else 2*bit1 (0/2); no other native touches it. Scripts skip intro cams and goal fallbacks when ==1. Sorts after _FORCE_GAMEPLAY_CAM_*, before _GET_ARE_DOOR_*."
}
```
