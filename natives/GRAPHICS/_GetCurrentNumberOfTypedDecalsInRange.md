---
ns: GRAPHICS
aliases: ["_GET_CURRENT_NUMBER_OF_TRACKED_SOURCES_AT_COORDS"]
confidence: rage.tools estimate low
---
## _GET_CURRENT_NUMBER_OF_TYPED_DECALS_IN_RANGE

```c
// 0x5A1D052797B8F304
int _GET_CURRENT_NUMBER_OF_TYPED_DECALS_IN_RANGE(Hash p0, Vector3 p1, float p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x03C093A0",
 "calls": 3,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "LOW: hash -> type via the map of _REQUEST_SCRIPTED_DECAL_TEXTURES (0x14ab3cbf8), then counts 0x290-byte records of 0x14a226be4 (store of _DOES_VEHICLE_HAVE_DAMAGE_DECALS) of that type whose sphere meets coords+radius. duitractor sums two types."
}
```
