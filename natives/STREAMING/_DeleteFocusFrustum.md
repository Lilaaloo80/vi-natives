---
ns: STREAMING
aliases: ["_DELETE_STREAMING_FRUSTUM"]
confidence: rage.tools iter2-medium
---
## _DELETE_FOCUS_FRUSTUM

```c
// 0xB1F9F3E4F917063E
void _DELETE_FOCUS_FRUSTUM(Any* p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C07090",
 "calls": 39,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Looks up frustum pool 0x14712b5f0 record (as _ADD_PREFETCH_FRUSTUM/_CONFIGURE_FOCUS_FRUSTUM), releases its streaming request (+0xc18) now and zeroes *handle; immediate twin of _DELETE_FOCUS_FRUSTUM_AFTER_TIME (sorts after it); cleanup beside CLEAR_HD_AREA"
}
```
