---
ns: MISC
aliases: ["_GET_REAL_ESTATE_LOCATIONS"]
confidence: rage.tools iter2-medium
---
## _GET_REAL_ESTATE_LOTS

```c
// 0xD87F2B4C6BC8E907
Any _GET_REAL_ESTATE_LOTS(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x0445EBF0",
 "calls": 42,
 "arg_cells": 1,
 "return_cells": 2,
 "evidence": "(estate hash) -> 2-cell array view {ptr +0x50, u16 count +0x58, stride 0x40}: the same 0x40-stride records _GET_LOT_INDEX_OF_ESTATE walks; realestate.cs tests element f_24 type hashes. Sorts _GET_REAL_ESTATE_HASHES < x < _GET_ROAD_NODE."
}
```
