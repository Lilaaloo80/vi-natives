---
ns: MISC
aliases: ["_GET_RESOURCE_GROUP_COUNT", "_GET_RELATIONSHIP_TIER_COUNT"]
confidence: rage.tools estimate low
---
## _GET_ROUTE_NODE_DATA_COUNT

```c
// 0xEA6D2F94BF0EA4A4
int _GET_ROUTE_NODE_DATA_COUNT(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04501910",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: flow_routes store (Dispose releases joaat flow_routes) record keyed by location id: copies its int array, returns count; shared loops 0x48C6(id,i) i < this. Must sort after _GET_RELATIONSHIP_VALUE, so ROUTE not LOCATION."
}
```
