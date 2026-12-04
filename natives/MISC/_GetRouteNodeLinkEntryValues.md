---
ns: MISC
aliases: ["_GET_RESOURCE_ITEM_KEY", "_GET_RELATIONSHIP_TIER_STAT_ENTRY"]
confidence: rage.tools estimate low
---
## _GET_ROUTE_NODE_LINK_ENTRY_VALUES

```c
// 0x7BD20023EF9828A2
Any _GET_ROUTE_NODE_LINK_ENTRY_VALUES(int p0, Hash p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04501A30",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 2,
 "evidence": "LOW: same link entry as 0x9615, element index (bounded) -> int array view (+0xc count, +0x10 ptr, size 4); shared adds each int to a set paired with 0x1F92's key."
}
```
