---
ns: PLAYER
confidence: rage.tools estimate low
---
## _SET_PLAYER_BEHAVIOUR_OVERRIDE_FLAGS

```c
// 0x54A7A9BEF9C3D1B2
void _SET_PLAYER_BEHAVIOUR_OVERRIDE_FLAGS(int p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04507C70",
 "calls": 53,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: same local-player record byte +4 |= mask or &= ~mask; scripts pass masks 1,2,4,8 during scripted vehicle cams and clear them at cleanup; 0xEB7F zeroes the byte. Flag meanings unknown."
}
```
