---
ns: MISC
aliases: ["GET_ZONE_PLAYER_IS_IN", "_GET_RELATIONSHIP_TIER_TABLE_HASH"]
confidence: rage.tools estimate low
---
## _GET_ROUTE_SET_HASH

```c
// 0x1686F04F5757B0FB
Hash _GET_ROUTE_SET_HASH();
```

## Return value

## Research
```json
{
 "rva": "0x04501BF0",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: () -> first dword of the flow_routes store root (0 when not loaded); Method_5 of the flow-routes class beside 0x77F6. Sorts after the ROUTE_NODE getters, before _GET_SCRIPT_AREAS_PLAYER_IS_IN."
}
```
