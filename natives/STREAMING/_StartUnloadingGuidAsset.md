---
ns: STREAMING
aliases: ["_0x82206BF62D26A401"]
confidence: rage.tools estimate low
---
## _START_UNLOADING_GUID_ASSET

```c
// 0x82206BF62D26A401
BOOL _START_UNLOADING_GUID_ASSET(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CD91E0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: Guid -> id (map 0x147ed5820); 14292eff0 on manager 0x1499aa6b8 takes its 0x50 record off active list +0x20 and releases it unless still loaded, else re-adds; returns 1 if released or no id; undoes 0xD439. Window START_TRACKING_ACTIVITY..STOP_CAM_POINTING."
}
```
