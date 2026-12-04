---
ns: PLAYER
confidence: rage.tools estimate low
---
## _SET_VEHICLE_RESPONDS_TO_PLAYER

```c
// 0xDB92BB9C153F1B6B
void _SET_VEHICLE_RESPONDS_TO_PLAYER(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04508FB0",
 "calls": 4,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: vehicle comp (getter shared only with _SET_VEHICLE_DESTRUCTION_MODE) +0x4a9 bit5 = !toggle and global territory block +0x5f3 = !toggle; scripts pass 0 before _FORCE_PROP_STATE and door locks (carthief). Noun a guess."
}
```
