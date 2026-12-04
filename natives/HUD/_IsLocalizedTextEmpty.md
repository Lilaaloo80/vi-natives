---
ns: HUD
confidence: rage.tools exe-ghidra-medium
---
## _IS_LOCALIZED_TEXT_EMPTY

```c
// 0x018EAFFAA2C501E5
BOOL _IS_LOCALIZED_TEXT_EMPTY(Any text);
```

## Parameters
* **text**:

## Return value

## Research
```json
{
 "rva": "0x03758A20",
 "calls": 72,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "After _CREATE_LOCALIZED_TEXT in the sorted text block. 141323480: null object -> true, else calls obj+0x18 vfunc +0x48 (null inner -> true). Scripts use !result to decide a text field has content."
}
```
