---
ns: PED
confidence: rage.tools estimate low
---
## _SET_PED_GAMEPLAY_RESPONSE_FLAG

```c
// 0x1E9DC3DD4AF70C88
void _SET_PED_GAMEPLAY_RESPONSE_FLAG(Ped p0, int p1, BOOL p2, BOOL p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x04BD8ED0",
 "calls": 453,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "LOW: sets/clears bit flag in ped comp 0x20 bitset +0x2f8 (4th arg picks word +0x2fc); getter _GET_PED_GAMEPLAY_RESPONSE_FLAG (0xA037) reads both, else a default table; twin of _SET_PED_GAMEPLAY_FLAG (+0x2f0). Window FLAG..GRAVITY."
}
```
