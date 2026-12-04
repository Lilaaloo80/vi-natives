---
ns: STREAMING
aliases: ["_CONFIGURE_STREAMING_FRUSTUM", "_CONFIGURE_FOCUS_FRUSTUM"]
confidence: rage.tools iter2-medium
---
## _CONFIGURE_PREFETCH_FRUSTUM

```c
// 0xCA35EE86ED344EC8
void _CONFIGURE_PREFETCH_FRUSTUM(int p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C067E0",
 "calls": 14,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Looks up the handle _ADD_PREFETCH_FRUSTUM returns and, by mode 0..4, sets its bytes +0x40/+0x44/+0x46/+0x4c/+0x4d and +0x38 (500 or 0xffff); 14 sites call it right after _ADD_PREFETCH_FRUSTUM. Sorts _COMMIT_ < x < Confirm."
}
```
