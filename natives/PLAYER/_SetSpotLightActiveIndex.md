---
ns: PLAYER
confidence: rage.tools estimate low
---
## _SET_SPOT_LIGHT_ACTIVE_INDEX

```c
// 0x52D6F505B13A14A4
void _SET_SPOT_LIGHT_ACTIVE_INDEX(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04508AA0",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: writes managed-light manager 0x14a02d000 +0x5c (beside +0x58 custom-lights enable); records at +0x28 hold the spot angles _GET_SPOT_LIGHT_INNER_ANGLE reads. gamemodes passes the selected light entry or -1."
}
```
