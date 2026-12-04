---
ns: STREAMING
aliases: ["_IS_SWITCH_ALT_STAGE_WAITING"]
confidence: rage.tools estimate low
---
## _IS_SWITCH_LOADING_COMPLETE

```c
// 0x9BBE0965B5E99A20
BOOL _IS_SWITCH_LOADING_COMPLETE();
```

## Return value

## Research
```json
{
 "rva": "0x044603A0",
 "calls": 12,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: true when a switch runs with type 4 (multi, 1476d4a40), manager active, inter-character state 4, halt bit 0x4 still set and all 0x5f ready bits of 1476d4c58; scripts wait on it, then clear the halt. Before IS_SWITCH_READY_FOR_DESCENT."
}
```
