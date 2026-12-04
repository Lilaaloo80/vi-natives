---
ns: MISC
confidence: rage.tools estimate low
---
## _GET_COMPOUND_ITEM_DATA

```c
// 0x204BCBA2DC0FB235
Any _GET_COMPOUND_ITEM_DATA(Hash p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03C090D0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 2,
 "evidence": "LOW: compound record (142afa5a0) 24-byte entries +0xd0 (count +0xd8) matched by key -> array view {ptr, count, elem 8}; shared.cs keys it by a level-entry field and reads each element as item hash + ushort quantity priced with sell_shop_default."
}
```
