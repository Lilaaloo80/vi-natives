---
ns: GRAPHICS
confidence: rage.tools estimate low
---
## _SET_PHOTO_MODE_ACTIVE_THIS_FRAME

```c
// 0x21A3A4042A77F3DC
void _SET_PHOTO_MODE_ACTIVE_THIS_FRAME();
```

## Research
```json
{
 "rva": "0x03C15AD0",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: copies the frame counter 0x14abbef40 into 0x14692cf48 (THIS_FRAME stamp). visitcow calls it right before FREE_MEMORY_FOR_HIGH_QUALITY_PHOTO/BEGIN_TAKE_HIGH_QUALITY_PHOTO, gamemodes in its photo flow; reader not traced. Sorts _SET_PED_..<x<_SET_PLAYER_.."
}
```
