---
ns: MISC
aliases: ["_GET_VALID_TARGET_COUNT_OF_TERRITORY"]
confidence: rage.tools estimate low
---
## _GET_UNRESOLVED_TARGET_COUNT_OF_COMPOUND

```c
// 0xA41BBA6BCF0EC57E
int _GET_UNRESOLVED_TARGET_COUNT_OF_COMPOUND(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C0CAE0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: (compound hash) -> ushort +0xb8 of the compound record, the count of the array _GET_TARGETS_OF_COMPOUND returns (+0xb0/+0xb8); a faction routine returns when non-zero. Must sort after _GET_UNITS_OF_COMPOUND; 'unresolved' is a guess"
}
```
