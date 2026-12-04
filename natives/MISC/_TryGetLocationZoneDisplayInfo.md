---
ns: MISC
aliases: ["_UI_CONTEXT_GET_TEXT_LABEL"]
confidence: rage.tools estimate low
---
## _TRY_GET_LOCATION_ZONE_DISPLAY_INFO

```c
// 0xBA435D08165B8026
BOOL _TRY_GET_LOCATION_ZONE_DISPLAY_INFO(int p0, int p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x0450A250",
 "calls": 8,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: map-1 twin of 0x6C86: per-state sub-map, copies 4 cells whose +16/+20 are name/description labels; shared.cs tries it after 0x6C86 with _GET_CONTENT_LOCATION_STATE then 0. ZONE guessed."
}
```
