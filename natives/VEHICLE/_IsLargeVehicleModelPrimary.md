---
ns: VEHICLE
aliases: ["IS_MODEL_REQUESTED", "_IS_MODEL_EXCEEDING_PRIMARY_SIZE_LIMIT"]
confidence: rage.tools iter1-medium
---
## _IS_LARGE_VEHICLE_MODEL_PRIMARY

```c
// 0x16B21D1D1304863F
BOOL _IS_LARGE_VEHICLE_MODEL_PRIMARY(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x0445F8F0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "0x0445F8F0->0x04482df0->0x142b23620 checks vehicle model info (type 5) 3D bbox extents against limit 0x147bd5b30/38 (1/1); wrapped in native.cs:19810 beside 0XCB82/0X0D47/0XE3E9. Renamed from _IS_MODEL_EXCEEDING_* to sort in GET_VEHICLE_NODE_PROPERTIES..IS_LOAD_SCENE_ACTIVE."
}
```
