---
ns: MISC
aliases: ["_TRY_GET_POI_WITH_FILTER", "_TRY_GET_LOCATION_WITH_FILTER"]
confidence: rage.tools r1-medium
---
## _TRY_GET_MATCHING_DISPLAY_MEDIA_WITH_FILTER

```c
// 0x8B0CFD21E25B51C4
BOOL _TRY_GET_MATCHING_DISPLAY_MEDIA_WITH_FILTER(Any p0, Any p1, Any p2, Hash p3, int p4, Any p5, Any* p6, BOOL p7);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:
* **p5**:
* **p6**:
* **p7**:

## Return value

## Research
```json
{
 "rva": "0x03E92D90",
 "calls": 3,
 "arg_cells": 8,
 "return_cells": 1,
 "evidence": "Matches tag arrays in display-media map 0x1498f81e0 (as _TRY_GET_DISPLAY_MEDIA_INFO), fills the same 5-cell media record +0x18..+0x24 via 1414bfe90, shared only with media natives 0xE303/0x8FA3. Not a location; sorts just before ..._MEDIA."
}
```
