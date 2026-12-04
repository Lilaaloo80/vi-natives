---
ns: STREAMING
aliases: ["_REFRESH_SCRIPTED_SPOT_LIGHT"]
confidence: rage.tools estimate low
---
## _REFRESH_PREFETCH_FRUSTUM

```c
// 0x2FAD4E388F044CC2
void _REFRESH_PREFETCH_FRUSTUM(Any p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C101C0",
 "calls": 7,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: pool 0x14712b5f0 record (same as _ADD/_CONFIGURE/_IS_PREFETCH_FRUSTUM_VALID); if +0x41==1 sets +0xc10=-1, +0xc24=0 so the request reissues; called after _UPDATE_SCRIPTED_PREFETCH_FRUSTUM. Noun aligned; Read<x<Register fits."
}
```
