---
ns: GRAPHICS
aliases: ["_GET_STATUS_OF_TRANSFER_PHOTO", "_GET_STATUS_OF_GALLERY_PHOTO_TEXTURE"]
confidence: rage.tools iter1-high
---
## _STATUS_OF_LOAD_GALLERY_PHOTO_TEXTURE

```c
// 0x3A44BF3B9E8247F2
int _STATUS_OF_LOAD_GALLERY_PHOTO_TEXTURE(int p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03C17280",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "0x03C17280->143c22800 finds (photoId, 0x400+hiRes*0x400+mode*0x10) in 1478cce70, returns 2 if absent, 1 while load op 5 is queued (1428be2d0), else 0/2 via 1428be290; polled after 0x38CDAD58 (op 5); fits START_SCRIPT_FIRE..STOP_BINK_MOVIE."
}
```
