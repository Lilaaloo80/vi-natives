---
ns: MISC
aliases: ["GET_WORLD_POINT_OFFSET", "_GET_RELATIONSHIP_TIER_STAT_REWARDS"]
confidence: rage.tools estimate low
---
## _GET_ROUTE_NODE_LINK_VALUE_PAIRS

```c
// 0x4F82B1292711B1BA
Any _GET_ROUTE_NODE_LINK_VALUE_PAIRS(int p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04501B80",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 2,
 "evidence": "LOW: twin of 0xAFEF on the same link entry, array view at +0x30 with 16-byte elements; shared Method_18/19 counts it and copies a 2-cell element per index."
}
```
