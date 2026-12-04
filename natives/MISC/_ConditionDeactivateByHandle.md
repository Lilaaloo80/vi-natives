---
ns: MISC
confidence: rage.tools iter2-medium
---
## _CONDITION_DEACTIVATE_BY_HANDLE

```c
// 0xB82973D8CEC7B558
BOOL _CONDITION_DEACTIVATE_BY_HANDLE(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CCF640",
 "calls": 38,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Validates handle against slot table 149df79f8 (generation +6), unlinks it from active set 149df7a28 and frees the slot; returns validity. Scripts pass a stored handle then clear it. DeactivateByHandle sorts before Deactivate (shorter-after rule)."
}
```
