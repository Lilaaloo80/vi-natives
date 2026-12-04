---
ns: GRAPHICS
confidence: rage.tools iter1-high
---
## _GET_CURRENT_NUMBER_OF_LOCAL_PHOTOS

```c
// 0x84E2FFF3873A9475
int _GET_CURRENT_NUMBER_OF_LOCAL_PHOTOS();
```

## Return value

## Research
```json
{
 "rva": "0x03C092F0",
 "calls": 5,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "0x03C092F0->0x03c31380 counts local photos in 0x1478cce70 (count 0x1478cdb80) matching current owner (0x142895cf0); paired with GET_MAX_NUMBER_OF_LOCAL_PHOTOS in visitcow/saharadelivery/gamemodes. Exact RDR3 community _GET_CURRENT_NUMBER_OF_LOCAL_PHOTOS (not CLOUD_PHOTOS)."
}
```
