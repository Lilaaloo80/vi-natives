---
ns: MISC
aliases: ["GET_WANTED_LEVEL_TIME", "_GET_RELATIONSHIP_TIER_HASH"]
confidence: rage.tools estimate low
---
## _GET_ROUTE_NODE_HASH

```c
// 0xC1C129DDC33173A2
Hash _GET_ROUTE_NODE_HASH(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04501970",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: flow_routes store +0x28/+0x30 32-byte records bsearched by location id, returns int +0xc (0 if absent); +8 of the same record is 0x4120. Plain getter (Method_10) of the flow-routes script class."
}
```
