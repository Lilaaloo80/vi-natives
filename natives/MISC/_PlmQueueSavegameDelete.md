---
ns: MISC
aliases: ["_PLAYER_REQUEST_JOB", "_PLM_CANCEL_SAVEGAME_OPERATION"]
confidence: rage.tools estimate low
---
## _PLM_QUEUE_SAVEGAME_DELETE

```c
// 0x9A57564FCCB72942
BOOL _PLM_QUEUE_SAVEGAME_DELETE(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E8EA70",
 "calls": 12,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: slot 0/1 picks op record 1478b2700/18 (distinct from QUEUE ops 26c0/2730), stores slot, pushes on 24-entry savegame ring 1478ccca0 unless queued; scripts call it only when _SLOT_HAS_VALID_SAVEGAME(slot) is true. DELETE guessed; sorts before _PLM_QUEUE_*."
}
```
