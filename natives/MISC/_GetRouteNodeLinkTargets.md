---
ns: MISC
aliases: ["GET_WORLD_POINT_FORWARD", "_GET_RELATIONSHIP_TIER_STAT_REQUIREMENTS"]
confidence: rage.tools estimate low
---
## _GET_ROUTE_NODE_LINK_TARGETS

```c
// 0xAFEFEECB03608D2A
Any _GET_ROUTE_NODE_LINK_TARGETS(int p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04501B10",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 2,
 "evidence": "LOW: node record by id, 64-byte link entry by key, array view at +0x20 of 8-byte ids; shared counts/indexes it and resolves each element through the location class template getter (they are location ids)."
}
```
