---
ns: DATAFILE
aliases: ["PARSEDDATA_TRY_GET_UINT"]
confidence: rage.tools iter2-medium
---
## _PARSEDDATA_TRY_GET_INT64

```c
// 0xBC20BCC96319F611
BOOL _PARSEDDATA_TRY_GET_INT64(int p0, Hash p1, Any* p2, int p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Return value

## Research
```json
{
 "rva": "0x03CD52A0",
 "calls": 1,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "Same lookup and 64-bit reader (int/float/string ptr) written to *out; wrapper Method_5 sits after Method_4=TRY_GET_INT. Sorts between TRY_GET_HASH and TRY_GET_INT (longer form first)."
}
```
