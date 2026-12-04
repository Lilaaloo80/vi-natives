---
ns: GRAPHICS
aliases: ["_GET_STATUS_OF_SORTED_PHOTO_LIST"]
confidence: rage.tools iter1-high
---
## _STATUS_OF_LOAD_ALL_GALLERY_PHOTOS

```c
// 0xFBD63755D7BFF6D3
int _STATUS_OF_LOAD_ALL_GALLERY_PHOTOS();
```

## Return value

## Research
```json
{
 "rva": "0x03C17230",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "0x03C17230->143c22840 walks local photo table 1478cce70 via 1428bdf90 for gallery flags (1), returning 1 pending, 0/2 done/failed; polled in shared.cs after 0xBF720201 (load-all gallery photos); STATUS_OF_* fits START_SCRIPT_FIRE..STOP_BINK_MOVIE."
}
```
