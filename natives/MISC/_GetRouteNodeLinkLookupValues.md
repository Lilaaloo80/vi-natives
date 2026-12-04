---
ns: MISC
aliases: ["GET_WORLD_POINT_COORDS", "_GET_RELATIONSHIP_TIER_STAT_LIST"]
confidence: rage.tools estimate low
---
## _GET_ROUTE_NODE_LINK_LOOKUP_VALUES

```c
// 0x310E70095B7F69CA
Any _GET_ROUTE_NODE_LINK_LOOKUP_VALUES(int p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04501AA0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 2,
 "evidence": "LOW: flow_routes second table +0x40/+0x48: bsearch node by id, then sorted 24-byte entries by key; returns array view {ptr,count,8}. Shared Method_20 returns it raw. Order forces it between 0x7BD2 and 0xAFEF."
}
```
