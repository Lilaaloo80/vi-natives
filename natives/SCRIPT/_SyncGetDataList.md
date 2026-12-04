---
ns: SCRIPT
aliases: ["_SYNC_GET_DATA_PAIR"]
confidence: rage.tools estimate low
---
## _SYNC_GET_DATA_LIST

```c
// 0xED88418E78E0E0C3
BOOL _SYNC_GET_DATA_LIST(Hash p0, int p1, Any* p2, Any* p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Return value

## Research
```json
{
 "rva": "0x044656E0",
 "calls": 3,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "LOW: 14447aff0 -> 142b247a0: record by hash (1414d9d20, as _SYNC_GET_INFO_BY_HASH), binary search by key; writes an 8-byte value and a {ptr, count, stride 8} view; scripts zero both outs. Placeholder family noun kept"
}
```
