---
ns: MISC
aliases: ["_GET_TARGETS_OF_TERRITORY"]
confidence: rage.tools estimate low
---
## _GET_TARGETS_OF_COMPOUND

```c
// 0xEA6B439C08E995B1
Any _GET_TARGETS_OF_COMPOUND(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C0C970",
 "calls": 9,
 "arg_cells": 1,
 "return_cells": 2,
 "evidence": "LOW: compound record (142afa5a0) array view {ptr +0xb0, count +0xb8, elem 0x24}; 0xA41B returns the same count. Scripts match an entity's decorator target id (0xEBA24C44) against element +0 and read state +0x18. Sorts _GET_SUNSET_TIME < x < GET_TIMECYCLE.."
}
```
