---
ns: GRAPHICS
aliases: ["_SYNC_TRY_REGISTER_CALLBACK"]
confidence: rage.tools iter2-medium
---
## _SYNC_TRY_REGISTER_SCREENSHOT_CALLBACK

```c
// 0x37CE04C68AA1A8A0
void _SYNC_TRY_REGISTER_SCREENSHOT_CALLBACK(Any p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04465A10",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Adds the delegate to the callback list of object 147453b90, the one _TAKE_SCREENSHOT_ASYNC (+0x28) and _TAKE_SCREENSHOT_CLEAR_CALLBACK use; gamemodes registers it in the same photo-mode setup. Sync prefix forced by window."
}
```
