---
ns: MISC
confidence: rage.tools estimate low
---
## _GET_LINKED_ITEMS

```c
// 0x004F03956E95666E
Entity _GET_LINKED_ITEMS(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CD2360",
 "calls": 4,
 "arg_cells": 1,
 "return_cells": 2,
 "evidence": "LOW: binary-searches the +0xa8 index (0x18-byte entries) of message/content singleton 0x1492dfb80 and returns a 2-cell span {ptr,count,stride 0x10}; scripts read its length (flag 0x04000000 branch). Sorts after _GET_IS_VEHICLE_ELIGIBLE_*, before 0x3B9F."
}
```
