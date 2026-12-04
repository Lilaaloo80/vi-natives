---
ns: MISC
aliases: ["_IS_ANY_TAG_NAME_REGISTERED"]
confidence: rage.tools exe-ghidra-medium
---
## _IS_CONTEXT_GOAL_ACTIVE

```c
// 0x5BCEDE49ECAADB25
BOOL _IS_CONTEXT_GOAL_ACTIVE(Hash goalContext);
```

## Parameters
* **goalContext**:

## Return value

## Research
```json
{
 "rva": "0x03C0D770",
 "calls": 99,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "(hash) -> swiss-table membership test on DAT_147bc5d50/58 (0x20-byte slots). Scripts call ACTIVATE_GOAL_CONTEXT(h) only when it returns false for the same h, and return early when true. IS_GOAL_CONTEXT_ACTIVE would sort outside the window."
}
```
