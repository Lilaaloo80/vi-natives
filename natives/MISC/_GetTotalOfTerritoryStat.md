---
ns: MISC
aliases: ["_GET_TOTAL_OF_COMPOUND_STAT"]
confidence: rage.tools iter2-medium
---
## _GET_TOTAL_OF_TERRITORY_STAT

```c
// 0xE7175C2A1C48FDFE
int _GET_TOTAL_OF_TERRITORY_STAT(Hash p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03C0CA20",
 "calls": 33,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "(compound hash, kind) -> record (142ace480) int +8/+0xc/+0x10/+0x14 for kinds 6/8/9/10, else 0: exact getter of _SET_TOTAL_OF_TERRITORY_STAT (same kinds/fields), so shares its noun. Scripts test kind 8/9 > 0"
}
```
