---
ns: INVENTORY
confidence: rage.tools estimate low
---
## _INVENTORY_IS_SCRIPT_INVENTORY_ID

```c
// 0xDD3CEDB4D0457EDD
BOOL _INVENTORY_IS_SCRIPT_INVENTORY_ID(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E8AC90",
 "calls": 106,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: pure id-class test, top byte 0xC0 (class holding the reserved mission ids) or 0xD0 (_INVENTORY_IS_RUNTIME_INVENTORY_ID class); scripts gate UNLOCK_IS_UNLOCKED on it; what the class means is a guess."
}
```
