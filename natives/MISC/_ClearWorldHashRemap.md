---
ns: MISC
aliases: ["_CLEAR_WORLD_LOCATION_SWAP"]
confidence: rage.tools estimate low
---
## _CLEAR_WORLD_HASH_REMAP

```c
// 0x643DD00429F52E8E
void _CLEAR_WORLD_HASH_REMAP(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03CCE620",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: 143cea4e0 erases the key from map 0x149e25450, the map _SET_WORLD_HASH_REMAP fills; the content-location code (142efd../142f01..) looks location hashes up in it. One call after 0x480014E54CD33903(id, 0). Twin noun; meaning a guess"
}
```
