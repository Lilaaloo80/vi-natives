---
ns: MAP
aliases: ["_SET_MAP_POI_VISIT_TRACKING", "_SET_MAIN_UI_NAVIGATION_TRACKING"]
confidence: rage.tools iter2-medium
---
## _SET_MAP_LOCATION_VISIT_TRACKING_ENABLED

```c
// 0xCB698BE5499AABE9
void _SET_MAP_LOCATION_VISIT_TRACKING_ENABLED(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03E90B20",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Stores flag 1498f8088 read by 0xDB55/0x1911; on false frees the visited-location set 1498f8090 and resets the zone groups 1498f8148 (helper shared with _SET_CURRENT_MAP_ZONE); gamemodes sets 1 when the map UI opens, 0 on close; < SET_MAX_WANTED_LEVEL"
}
```
