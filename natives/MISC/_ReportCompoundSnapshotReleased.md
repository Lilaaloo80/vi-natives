---
ns: MISC
aliases: ["_REMOVE_VISIT_OF_TERRITORY", "_REMOVE_WORLD_SNAPSHOT_REQUEST"]
confidence: rage.tools estimate low
---
## _REPORT_COMPOUND_SNAPSHOT_RELEASED

```c
// 0x5B04A4E43A3A5641
void _REPORT_COMPOUND_SNAPSHOT_RELEASED(Hash p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C11740",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: if compound record +0x28 equals owner, zeroes the (owner,flags) pair +0x28/+0x2c that _ADJUST_COMPOUND_SNAPSHOT_FLAGS sets and posts compound event 2; the one call precedes _DELETE_SNAPSHOT_OF_COMPOUND with the same args."
}
```
