---
ns: GRAPHICS
aliases: ["_GET_STATUS_OF_PHOTO_SLOT_OPERATION"]
confidence: rage.tools iter1-high
---
## _STATUS_OF_DELETE_LOCAL_PHOTO

```c
// 0x9608BA7361EBD265
int _STATUS_OF_DELETE_LOCAL_PHOTO(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C171D0",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "0x03C171D0->143c22850 returns 1 while op kind 9 is queued (1428be080), else 2 if photoId remains in local photo table 1478cce70 or 0 once deleted; polled after 0x3F61A01D (op 9); STATUS_OF_* fits START_SCRIPT_FIRE..STOP_BINK_MOVIE."
}
```
