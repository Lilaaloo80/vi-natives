---
ns: MISC
aliases: ["_TRY_GET_POI_ATTRIBUTES", "_TRY_GET_LOCATION_AREA_TAGS"]
confidence: rage.tools iter2-medium
---
## _TRY_GET_DISPLAY_MEDIA_TAGS

```c
// 0xA438C806B972B667
BOOL _TRY_GET_DISPLAY_MEDIA_TAGS(Hash p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03E92A80",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Same lookup as 0xE7A0 (_TRY_GET_DISPLAY_MEDIA_INFO), copies only the first 24 bytes (tag list); the 'ad' media slot (tags ad/Small/medium/Large) and a classifier scanning tag hashes use it. Sorts right after the info twin."
}
```
