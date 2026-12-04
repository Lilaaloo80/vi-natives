---
ns: PED
confidence: rage.tools exe-ghidra-medium
---
## _IS_PED_GROUP_ACTIVE

```c
// 0xDC00F71BFBAAAB90
BOOL _IS_PED_GROUP_ACTIVE(Entity group);
```

## Parameters
* **group**:

## Return value

## Research
```json
{
 "rva": "0x04BD0750",
 "calls": 13,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "group handle -> same depth-1 resolve as DOES_GROUP_EXIST (FUN_144be7b90 -> group lookup) != 0; scripts store a created group and recreate it when this returns 0"
}
```
