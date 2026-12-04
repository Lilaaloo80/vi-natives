---
ns: OBJECT
confidence: rage.tools estimate low
---
## _GET_FISHING_ROD_STATE_FLAG

```c
// 0xE18BBEDBDDCB13CC
BOOL _GET_FISHING_ROD_STATE_FLAG(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A831D0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: same rod resolver and extension 0xF8C4FCF4; returns bit 3 of byte +0x29 (not the +0x2c mask _SET_FISHING_ROD_STATE_FLAGS writes). One story000 site gates state 4 on it. Between _GET_FISHING_REEL_INPUT and 0x516C"
}
```
