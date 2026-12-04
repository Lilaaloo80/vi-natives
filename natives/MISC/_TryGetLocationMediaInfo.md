---
ns: MISC
aliases: ["_TRY_GET_POI_INFO", "_TRY_GET_LOCATION_INFO"]
confidence: rage.tools estimate low
---
## _TRY_GET_LOCATION_MEDIA_INFO

```c
// 0xE303B820846F6E53
BOOL _TRY_GET_LOCATION_MEDIA_INFO(Hash p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03E92C70",
 "calls": 6,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: script-context gated lookup in map 0x1498F8200; out holds two ints and a MediaEntryTags list that feed MediaDisplaySaveData; ids come from a coords->zone hash, default 0x63B37718. Window ENTRY_COUNT < x < NAME_HASH."
}
```
