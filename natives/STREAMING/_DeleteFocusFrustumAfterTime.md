---
ns: STREAMING
aliases: ["_DELETE_STREAMING_FRUSTUM_AFTER_TIME"]
confidence: rage.tools iter2-medium
---
## _DELETE_FOCUS_FRUSTUM_AFTER_TIME

```c
// 0x08E7C6BC9F842D48
void _DELETE_FOCUS_FRUSTUM_AFTER_TIME(Any* p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C07040",
 "calls": 11,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Same handle pool as _ADD_PREFETCH_FRUSTUM/_CONFIGURE_FOCUS_FRUSTUM: sets +0xc10=0, lifetime min(s,60)*1000 ms at +0, auto-release +0x4b=1, zeroes the script handle; called right after create+configure. Sorts DELETE_ENTITY < x < _DELETE_FOCUS_FRUSTUM."
}
```
