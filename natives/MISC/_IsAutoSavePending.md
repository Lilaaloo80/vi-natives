---
ns: MISC
confidence: rage.tools iter1-medium
---
## _IS_AUTO_SAVE_PENDING

```c
// 0xCAF5A18E7A234107
BOOL _IS_AUTO_SAVE_PENDING();
```

## Return value

## Research
```json
{
 "rva": "0x0445F840",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "0x0445F840->0x04482e20 returns true if savegame state 0x149df77c4==7 or 24-slot ring 0x1478ccca0 holds op kind 0x12 (cf. _IS_AUTOSAVE_QUEUED op 0x10, _IS_SAVE_IN_PROGRESS state 6). shared.cs:788964 gates save resets; op 0x12 unproved as GTA5 IS_AUTO_SAVE_IN_PROGRESS."
}
```
