---
ns: MISC
aliases: ["_GET_HASH_SET_CONTAINS"]
confidence: rage.tools estimate low
---
## _GET_HELD_LOCATION_CATEGORY

```c
// 0x47B44F3D493AC37E
BOOL _GET_HELD_LOCATION_CATEGORY(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CD20F0",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: true when the hash is in int list 0x149e253a0 (count 0x149e2539c), the global list _SET_HELD_LOCATION_CATEGORY maintains; gamemodes saves the state of 0x9559B6BD/0xBD25851A before holding them. Sorts _GET_HASH_OF_LOCATION_TYPE < x < _GET_HIDDEN_*."
}
```
