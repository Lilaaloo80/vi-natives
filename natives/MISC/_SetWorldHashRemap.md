---
ns: MISC
confidence: rage.tools estimate low
---
## _SET_WORLD_HASH_REMAP

```c
// 0xEDE645B8F66C2A6D
void _SET_WORLD_HASH_REMAP(Hash p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03CD8CB0",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: when a != b inserts a -> b into map 0x149e25450, read by content-location routines 142efd../142f01..; scripts pass (location, discoverable attribute hash) and (location, name hash of a Guid). Window SET_WANTED_RESPONSE_MODE..SET_YEAR_OF..; noun a guess"
}
```
