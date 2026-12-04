---
ns: MISC
confidence: rage.tools iter2-stub
---
## _GET_DESCRIPTOR_ID_FOR_KIND_0

```c
// 0x54FBFE5B2B6420E1
int _GET_DESCRIPTOR_ID_FOR_KIND_0(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CD1580",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Stub: handler returns its argument unchanged (identity cast, no call). shared.cs sets record.f_10 = X(record.f_C) for kind-0 records and uses 0x3B39 for kind 1; name rests only on that pairing and the GetDe..GetDi slot."
}
```
