---
ns: SCRIPT
aliases: ["_ACKNOWLEDGE_STATE_CHANGES_COMPLETE"]
confidence: rage.tools iter2-medium
---
## _ACKNOWLEDGE_SAVE_DATA_REGISTRATION_COMPLETE

```c
// 0x29C54BAFD6B2D9CC
BOOL _ACKNOWLEDGE_SAVE_DATA_REGISTRATION_COMPLETE();
```

## Return value

## Research
```json
{
 "rva": "0x044FBA80",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW verb: query, true only when every child registry in 147bc4780 has the +0x38 flag 0x503A sets; shared.cs ORs 256 into a not-ready mask when false, beside _SAVEGAME_IS_IN_PROGRESS/_IS_LOAD_PENDING. Must sort < ACTIVATE_PHYSICS."
}
```
