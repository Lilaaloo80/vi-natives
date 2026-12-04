---
ns: MAP
aliases: ["_SET_REGION_INACTIVE", "_SET_RECENTLY_VIEWED_PAGE"]
confidence: rage.tools estimate low
---
## _SET_RECENTLY_VIEWED_MAP_LOCATION

```c
// 0x1911CB718B03970E
void _SET_RECENTLY_VIEWED_MAP_LOCATION(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03E91490",
 "calls": 11,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: location stack 1498f8058: pops when the id is the previous entry, else looks it up in the location table 1498f80a8 (_TRY_GET_LOCATION_*) and pushes or replaces, recording it under lock 149e25350 and as visited when tracking; gamemodes list"
}
```
