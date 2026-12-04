---
ns: MISC
confidence: rage.tools iter2-medium
---
## _IS_OF_LOCATION_TYPE

```c
// 0x2DA75B0B6ABD5FFE
BOOL _IS_OF_LOCATION_TYPE(int p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03CD45C0",
 "calls": 54,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Location record +0x10 type definition walked up its hierarchy; predicate 142f65e30 compares node type hash (the dword _GET_HASH_OF_LOCATION_TYPE reads); scripts pass shops/enterprises/ammunation/bar/liquor. Window IS_MOMENT_PASSED<x<IS_PED_DEFENSIVE."
}
```
