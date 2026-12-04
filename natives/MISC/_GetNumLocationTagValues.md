---
ns: MISC
aliases: ["GET_NTH_PLAYER_SPAWN_COORDS"]
confidence: rage.tools estimate low
---
## _GET_NUM_LOCATION_TAG_VALUES

```c
// 0x11B15EEA1371A386
Any _GET_NUM_LOCATION_TAG_VALUES(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04500800",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 2,
 "evidence": "LOW: flow_routes store table +0x10 (40-byte records, bsearch by id) -> int array view {ptr,count,4}; shared reads count and element 0. Same records as 0x6AB1/0xA04D; between _GET_NUM_LOCATION_LINKS_TO and 0x62AE."
}
```
