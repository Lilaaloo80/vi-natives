---
ns: MISC
aliases: ["_REMOVE_ROUTE"]
confidence: rage.tools iter2-medium
---
## _REMOVE_TRACK

```c
// 0x8FED2AE3D1F94C3E
void _REMOVE_TRACK(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04A8D060",
 "calls": 6,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Drops the hash from route request lists 0x14a4bbfb4/fc4, else decrements the refcount of its record in track map 0x14a4b9c58 (the map _TRACK_GET_NUM_ROUTES reads) and frees at zero; scripts pass the route hash at cleanup."
}
```
