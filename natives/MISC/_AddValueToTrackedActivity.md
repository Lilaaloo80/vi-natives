---
ns: MISC
aliases: ["ADVANCE_CLOCK_DATE", "_ADD_VALUE_TO_CONTENT_ITEM"]
confidence: rage.tools estimate low
---
## _ADD_VALUE_TO_TRACKED_ACTIVITY

```c
// 0x61BC3587F75FBDFC
void _ADD_VALUE_TO_TRACKED_ACTIVITY(Hash p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03CCD790",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: 143ceb040 finds the key in tracked-activity map 0x1492dff90 (records _START_TRACKING_ACTIVITY creates), inserts the int into the record's hash set (the one _ZERO_ACTIVITY_GUIDS empties) and marks it dirty. Sorts after _ADD_TO_SECONDS_SINCE_BASE_YEAR."
}
```
