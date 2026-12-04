---
ns: GRAPHICS
aliases: ["REQUEST_EARLY_LIGHT_CHECK"]
confidence: rage.tools estimate low
---
## _REQUEST_GALLERY_PHOTO_LIST

```c
// 0xBF720201793E14A2
void _REQUEST_GALLERY_PHOTO_LIST();
```

## Research
```json
{
 "rva": "0x03C11930",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: copies every handle of 0x1478cce70 of the current owner into 0x1478cda80 and queues a command (142895d80); called once GET_STATUS_OF_SORTED_LIST_OPERATION is 0, before polling _STATUS_OF_LOAD_ALL_GALLERY_PHOTOS."
}
```
