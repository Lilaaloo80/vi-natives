---
ns: MISC
aliases: ["_GET_RESOURCE_ITEM_COUNT", "_GET_RELATIONSHIP_TIER_STAT_COUNT"]
confidence: rage.tools estimate low
---
## _GET_ROUTE_NODE_LINK_ENTRY_COUNT

```c
// 0x96151F28F799DF19
int _GET_ROUTE_NODE_LINK_ENTRY_COUNT(int p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x045019D0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: 142b325d0 finds node record by id then 64-byte link entry by key; returns count of its 0x18-stride list. Shared Method_17 loops 0x1F92 and 0x7BD2 (id,key,i) i < this."
}
```
