---
ns: TASK
confidence: rage.tools exe-ghidra-medium
---
## _ASSISTED_MOVEMENT_SET_SPEED_SCALE

```c
// 0x99B14885FE70BBDB
void _ASSISTED_MOVEMENT_SET_SPEED_SCALE(float scale);
```

## Parameters
* **scale**:

## Research
```json
{
 "rva": "0x044FCAA0",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "(float): same assisted-movement controller, value clamped to [0,1] into +0x11B8 (the field 0x4384 resets); scripts pass 1.0 / 0 beside _ASSISTED_MOVEMENT_SET_STRENGTH(1,1)/(0,0); sorts RESET_STRENGTH < it < SET_STRENGTH; 'speed' is a guess"
}
```
