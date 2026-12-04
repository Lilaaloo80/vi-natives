---
ns: MISC
aliases: ["SET_GRAVITY_LEVEL", "_SET_ID_OF_ACTIVE_POI_SET"]
confidence: rage.tools estimate low
---
## _SET_HIGHLIGHTED_LOCATION

```c
// 0x469B4D7149A5CD26
void _SET_HIGHLIGHTED_LOCATION(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03E907E0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: leaf stores int to 1498f8044 in the location-system block (1498f8030 statuses, 1498f80b8 active set); gamemodes passes the location from _FIND_BLIP_LOCATION_AND_INDEX (or 0/-1) when its focus changes. No native reader found."
}
```
