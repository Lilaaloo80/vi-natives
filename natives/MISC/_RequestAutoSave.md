---
ns: MISC
aliases: ["REPLAY_SYSTEM_HAS_REQUESTED_A_SCRIPT_CLEANUP"]
confidence: rage.tools iter2-medium
---
## _REQUEST_AUTO_SAVE

```c
// 0x84760FFBBA83E5AF
BOOL _REQUEST_AUTO_SAVE();
```

## Return value

## Research
```json
{
 "rva": "0x04460FB0",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "Unless flag 149df77c0 set or op 1478b2688 already queued, resets the op and pushes it on the 24-slot savegame ring 1478ccca0 (as _REQUEST_SAVE with op 2680); returns queued. shared.cs Task<bool> method. AUTO_SAVE spelling as GTA V DO_AUTO_SAVE."
}
```
