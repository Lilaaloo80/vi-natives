---
ns: MISC
confidence: rage.tools estimate low
---
## _IS_NAMED_ITEM_AT_LOCATION

```c
// 0x7A09D1B9D71BABC0
BOOL _IS_NAMED_ITEM_AT_LOCATION(int p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03CD4560",
 "calls": 35,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: location type hierarchy visitor (144dd1a60) with predicate node->+0x10->+0x18 == hash; args shops/parent/uniquelooks/1010; twin of _IS_OF_LOCATION_TYPE (node first dword). Sits _IS_MOMENT_PASSED < x < _IS_OF_LOCATION_TYPE."
}
```
