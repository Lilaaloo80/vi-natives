---
ns: ENTITY
confidence: rage.tools estimate low
---
## _SYNC_GET_DATA_AT_ENTITY_INDEX

```c
// 0x1C176B256983924E
BOOL _SYNC_GET_DATA_AT_ENTITY_INDEX(Entity p0, int p1, Vector3* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04465490",
 "calls": 1,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "LOW: entity comp (+0x9c via 145162130) list +0x30[idx<+0x2c] -> +0xe0, copies 16 bytes +0x20; gamemodes loops idx 0..4 (light direction guess unproven). SyncGetEntity broke AsPlacement < x < BestMatch; placeholder kept in that SYNC run."
}
```
