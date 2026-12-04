---
ns: SCRIPT
confidence: rage.tools exe-ghidra-medium
---
## _TAG_CLEANUP_SCOPE_LIST

```c
// 0x61E8027667A9FFC6
void _TAG_CLEANUP_SCOPE_LIST(Hash list, Hash scope, int flags);
```

## Parameters
* **list**:
* **scope**:
* **flags**:

## Research
```json
{
 "rva": "0x04465F80",
 "calls": 294,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "145c4ca00 -> 141e68090(mgr, list, scope, flags, no filter): runs the cleanup worker on each member of a list in the scope; filterless twin of _TAG_CLEANUP_SCOPE_LIST_WITH_FILTER. Scripts pass 7-byte flags with f_6 = 6 or 31."
}
```
