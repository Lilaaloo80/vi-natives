---
ns: MISC
aliases: ["_TRY_IS_POI_OPEN_AT_TIME", "_TRY_GET_MATCHING_LOCATION"]
confidence: rage.tools iter2-medium
---
## _TRY_GET_MATCHING_DISPLAY_MEDIA

```c
// 0x8FA3EB75D0CF4B5B
BOOL _TRY_GET_MATCHING_DISPLAY_MEDIA(Any p0, Any p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x03E92E10",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Two HashString arrays matched by 141B81820, writes id and sub-records (1414BFE90, also used by 0xE303) into the same 5-cell record 0xE7A0 returns; called by the media class built from 0xE303 output with time-of-day tags."
}
```
