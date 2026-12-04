---
ns: MISC
aliases: ["SAVE_GALLERY_PHOTO_TO_SLOT", "_SAVE_COMPOUND_PROGRESS"]
confidence: rage.tools estimate low
---
## _SAVE_COMPOUND_TASK_PROGRESS

```c
// 0xFA642BD906057434
void _SAVE_COMPOUND_TASK_PROGRESS(int p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C120F0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: task record of the compound (142afa460, as _IS_TASK_OF_COMPOUND_*): current := min(stored, max), posts a type-2 change event and a type-3 event on reaching/leaving max. One call. RestoreCompound..<NAME<SaveHighQualityPhoto"
}
```
