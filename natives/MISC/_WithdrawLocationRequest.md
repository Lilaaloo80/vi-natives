---
ns: MISC
confidence: rage.tools estimate low
---
## _WITHDRAW_LOCATION_REQUEST

```c
// 0x8EB367D7044B2F79
BOOL _WITHDRAW_LOCATION_REQUEST(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CD9EA0",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: removes (script thread, hash) from list 0x1492dfb20 and on success erases the hash from set 0x149e25470 (142f6ce90), returning whether it was held; inverse of _SUBMIT_LOCATION_REQUEST, same 0x04229453 call site in shared.cs."
}
```
