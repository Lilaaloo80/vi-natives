---
ns: MISC
aliases: ["POI_GET_ADDRESS", "_TRY_GET_LOCATION_AREA_INFO"]
confidence: rage.tools iter2-medium
---
## _TRY_GET_DISPLAY_MEDIA_INFO

```c
// 0xE7A071149A73631C
BOOL _TRY_GET_DISPLAY_MEDIA_INFO(Hash p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03E92A20",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Map 0x1498F81E0 (0x48-byte entries, shared with 0xA438 and _TRY_GET_LOCATION_WITH_FILTER) fills a 5-cell record: 3 tag lists, id +0x18, +0x1C; media slot class (random pick over ids) iterates it. Window before _TRY_GET_LOCATION_BUILDING."
}
```
