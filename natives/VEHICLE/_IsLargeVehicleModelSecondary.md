---
ns: VEHICLE
aliases: ["IS_MODEL_STREAMING", "_IS_MODEL_EXCEEDING_SECONDARY_SIZE_LIMIT"]
confidence: rage.tools iter1-medium
---
## _IS_LARGE_VEHICLE_MODEL_SECONDARY

```c
// 0xCB82C893E35BE5B0
BOOL _IS_LARGE_VEHICLE_MODEL_SECONDARY(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x0445F950",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "0x0445F950->0x04482de0->0x142b23620 checks vehicle model info (type 5) 3D bbox extents against second limit 0x147bd5b20/28 (1/1); wrapped in native.cs:19805 beside 0X16B2/0X0D47/0XE3E9. Renamed to sort after 16B2 and before IS_LOAD_SCENE_ACTIVE."
}
```
