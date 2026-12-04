---
ns: MISC
aliases: ["COMPANION_RESET", "_CONTEXT_CLEAR_ALL"]
confidence: rage.tools r1-high
---
## _CONDITION_CLEAR_ALL

```c
// 0xD5FD94BF940D8933
void _CONDITION_CLEAR_ALL();
```

## Research
```json
{
 "rva": "0x03CCF600",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "Frees every entry of tables 0x149df7a28/7a30/7a50 and pool 0x149df79f8, the tables _CONDITION_ACTIVATE and _CONDITION_DEACTIVATE(_BY_HANDLE) use. CONTEXT sorted after all Condition* and broke the run; CONDITION sorts Activate<x<Deactivate."
}
```
