---
ns: MISC
aliases: ["GET_ZONE_POPULATION_TYPE", "_GET_RELATIONSHIP_TIER_TABLE_INDEX"]
confidence: rage.tools estimate low
---
## _GET_ROUTE_SET_INDEX

```c
// 0x77F6F7E56E58787C
int _GET_ROUTE_SET_INDEX();
```

## Return value

## Research
```json
{
 "rva": "0x04501C50",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: () -> second dword (+4) of the flow_routes store root, -1 when not loaded; Method_6 beside 0x1686. Index vs version is a guess."
}
```
