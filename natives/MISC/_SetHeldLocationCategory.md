---
ns: MISC
aliases: ["_SET_LOCATION_REGISTERED_FOR_SCRIPT", "_SET_HELD_LOCATION"]
confidence: rage.tools estimate low
---
## _SET_HELD_LOCATION_CATEGORY

```c
// 0x6DA2FD9E44C7B556
void _SET_HELD_LOCATION_CATEGORY(Hash p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03CD75A0",
 "calls": 138,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: adds/removes a (script id, hash) hold in list 0x1492dfaf0; first/last holder adds/erases the hash in global list 0x149e253a0 read by _GET_HELD_LOCATION_CATEGORY. Hashes: realestate, shops, rentals, collectibles, enterprises; noun guessed."
}
```
