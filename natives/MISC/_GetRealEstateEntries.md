---
ns: MISC
confidence: rage.tools estimate low
---
## _GET_REAL_ESTATE_ENTRIES

```c
// 0x7054A6E64AD67658
Any _GET_REAL_ESTATE_ENTRIES(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x0445EB40",
 "calls": 13,
 "arg_cells": 1,
 "return_cells": 2,
 "evidence": "LOW: (estate hash) -> 2-cell array view {ptr +0x40, u16 count +0x48, stride 0x10} of the estate definition (1414d9d20, as _GET_PROPERTY_INFO); realestate.cs matches element ids; sits ACTIVATION_HASHES < x < _GET_REAL_ESTATE_HASHES."
}
```
