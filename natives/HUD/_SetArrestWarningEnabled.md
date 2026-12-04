---
ns: HUD
confidence: rage.tools estimate low
---
## _SET_ARREST_WARNING_ENABLED

```c
// 0xF3A4CABAD7CC3D19
void _SET_ARREST_WARNING_ENABLED(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BF8530",
 "calls": 16,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: byte 14ab73228+0x3130 = arg; third of the +0x3130..0x3132 byte trio (order matches sort); shared.cs law-incident UI passes whether a UI context handle is active, beside _STATSTRACKER_SET_STATUS. Noun guessed."
}
```
