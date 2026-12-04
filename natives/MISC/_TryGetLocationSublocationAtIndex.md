---
ns: MISC
confidence: rage.tools iter2-medium
---
## _TRY_GET_LOCATION_SUBLOCATION_AT_INDEX

```c
// 0xA879DC766CAD02DF
BOOL _TRY_GET_LOCATION_SUBLOCATION_AT_INDEX(int p0, int p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04509E30",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Location map entry by id: when index < count +0x34, out = qword (+0x38)[index]; shared loops i < _TRY_GET_LOCATION_NUM_SUBLOCATIONS(id) and builds a child object from each. After NUM_SUBLOCATIONS."
}
```
