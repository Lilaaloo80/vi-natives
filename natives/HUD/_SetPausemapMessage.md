---
ns: HUD
aliases: ["_SET_PAUSE_MAP_MESSAGE"]
confidence: rage.tools estimate low
---
## _SET_PAUSEMAP_MESSAGE

```c
// 0x839E2CE34F6E837D
void _SET_PAUSEMAP_MESSAGE(Any p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044CE240",
 "calls": 7,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: copies the text (max 0x200) into the UI source +0x330 and posts change 0x18872d8f to 149e24da8; every site passes _CREATE_LOCALIZED_TEXT once right after MAP::_SET_PAUSEMAP_COORDS_WITH_RADIUS. Noun spelled as that peer."
}
```
