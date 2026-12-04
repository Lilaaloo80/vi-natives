---
ns: SCRIPT
aliases: ["_SAVEGAME_IS_IN_PROGRESS"]
confidence: rage.tools iter2-medium
---
## _SAVEGAME_IS_AUTOSAVE_ENABLED

```c
// 0x3CFB9100DA269303
BOOL _SAVEGAME_IS_AUTOSAVE_ENABLED();
```

## Return value

## Research
```json
{
 "rva": "0x04461D20",
 "calls": 4,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "returns byte +0x410 of the user settings object (vfunc +0x48 of 14aad3ce0+8); _REQUEST_SAVE refuses unless that byte == 1. shared.cs state methods skip (4) when false. Between _SAVEGAME_HAS_PERSCHAR_LOADED and _SAVEGAME_IS_LOAD_PENDING"
}
```
