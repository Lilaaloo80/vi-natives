---
ns: MISC
aliases: ["SET_GROUP_STREAMING_PRIORITY", "_SET_AREA_VALUE"]
confidence: rage.tools estimate low
---
## _SET_CACHED_ESTATE_GUID

```c
// 0x2F4A88ADBC88B9E7
void _SET_CACHED_ESTATE_GUID(Hash p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04462170",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: write twin of 38C1: finds the estate's group record in 147bd5a40 and stores the 16-byte GUID at +0x2C or in the matching sub-list slot. SET_ESTATE_* cannot sort in SetAssetGroup*..SET_CAM_SPLINE; CACHED guessed"
}
```
