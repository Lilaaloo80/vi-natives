---
ns: MISC
confidence: rage.tools iter2-high
---
## _CONDITION_IS_ACTIVE

```c
// 0xD0D3FDB70A5FEE95
BOOL _CONDITION_IS_ACTIVE(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CCF7C0",
 "calls": 3702,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Probes the open-addressed hash set 0x149df7a28/0x149df7a30 (cleared by _CONTEXT_CLEAR_ALL) for the hash; 3702 calls, typically if(!x) _CONDITION_ACTIVATE(x), args like flowchapter2complete. Between _CONDITION_GET_DATA and _CONTINUE_STORY_MODE"
}
```
