---
ns: OBJECT
confidence: rage.tools estimate low
---
## _IS_BREACHABLE_DOOR

```c
// 0xFB6559CAAF4BB56B
BOOL _IS_BREACHABLE_DOOR(Any p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CD3A20",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: 1/1; door record flags +0x34 & 0x200040 == 0x40. shared.cs treats a locked door as passable when this or 0x5ABD holds. Sorts _IS_BARRED_DOOR < x < _IS_BROKEN_DOOR; adjective guessed."
}
```
