---
ns: MISC
aliases: ["_QUEUE_SAVEGAME_OPERATION"]
confidence: rage.tools r1-medium
---
## _PLM_QUEUE_SAVEGAME_OPERATION

```c
// 0x25B9A814D864F969
BOOL _PLM_QUEUE_SAVEGAME_OPERATION(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E8EB30",
 "calls": 183,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Slot<2: arms slot record (op 1, param 0) and pushes it on the 24-entry save queue, true if queued; peer of _PLM_QUEUE_SAVEGAME_OPERATION_WITH_PARAM/_DELETE. RDR2 community name broke Pin..PopulateNow; PLM form sorts after _WITH_PARAM. [RDR2 same native: _QUEUE_SAVEGAME_OPERATION] [RDR2 same native: _QUEUE_SAVEGAME_OPER"
}
```
