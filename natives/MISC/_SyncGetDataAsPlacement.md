---
ns: MISC
aliases: ["_SYNC_GET_DATA_ARRAY_BY_HASH"]
confidence: rage.tools estimate low
---
## _SYNC_GET_DATA_AS_PLACEMENT

```c
// 0xE88811CD02DE54CE
BOOL _SYNC_GET_DATA_AS_PLACEMENT(Hash p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04465430",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: estate def -> its lots (+0x50); copies the 0x38-byte lot of type 0x1D300ECB or 0x8D1235CF to out (else owned-item path); story000 reads coords and heading f_20. Placeholder kept for order in the SYNC_GET_DATA block"
}
```
