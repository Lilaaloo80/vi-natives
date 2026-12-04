---
ns: MISC
aliases: ["GET_STATUS_OF_LOAD_MISSION_CREATOR_PHOTO", "_GET_SCRIPT_OBJECT_FROM_PENDING_BUFFER"]
confidence: rage.tools estimate low
---
## _GET_SCRIPT_GAME_MODE_PARAMS

```c
// 0x57CF6D095691C719
BOOL _GET_SCRIPT_GAME_MODE_PARAMS(Any* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C0C5E0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: takes the pending buffer at +0/+8 of game-mode singleton 0x14aae3b70 (as _GET_CURRENT_GAME_MODE_HASH), deserialises it into a new script object written to out, frees it; returns whether one was pending. gamemodes casts it."
}
```
