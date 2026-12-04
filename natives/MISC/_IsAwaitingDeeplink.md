---
ns: MISC
confidence: rage.tools estimate low
---
## _IS_AWAITING_DEEPLINK

```c
// 0x3D5707022479A126
BOOL _IS_AWAITING_DEEPLINK();
```

## Return value

## Research
```json
{
 "rva": "0x03CD3970",
 "calls": 7,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: 0/1: returns byte singleton+0x10, set when a promoted deeplink has type 4/5, cleared by _RELEASE_DEEPLINK(true) and written by _SET_AWAITING_DEEPLINK; every site is if (X) _SET_AWAITING_DEEPLINK(false). Sorts after _INITIATE_SCREEN_FADE_OUT."
}
```
