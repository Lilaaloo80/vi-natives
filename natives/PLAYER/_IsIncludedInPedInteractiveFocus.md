---
ns: PLAYER
aliases: ["_IS_IN_VIEW_OF_PLAYER", "_IS_INCLUDED_IN_PED_RECORD_LIST"]
confidence: rage.tools estimate low
---
## _IS_INCLUDED_IN_PED_INTERACTIVE_FOCUS

```c
// 0xFB7F68BFFB948678
BOOL _IS_INCLUDED_IN_PED_INTERACTIVE_FOCUS(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04502E00",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: true when ped +0x9c id is in the 0x30-byte record table DAT_1499aac20 that 0x1FA5 appends to (lock shared with REGISTER_*_INTERACTIVE_FOCUS) and 0xF707 releases; IsInUse..IsInteraction window."
}
```
