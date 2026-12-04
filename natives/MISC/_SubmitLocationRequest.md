---
ns: MISC
confidence: rage.tools estimate low
---
## _SUBMIT_LOCATION_REQUEST

```c
// 0xC3485200EFB3AAFE
BOOL _SUBMIT_LOCATION_REQUEST(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CD9540",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: records (script thread +0x348, hash) in list 0x1492dfb20 unless present, then inserts the hash into set 0x149e25470 (also fed 0x9CF6DB27 by the location scope code); returns success. Twin _WITHDRAW_LOCATION_REQUEST; shared.cs passes 0x04229453."
}
```
