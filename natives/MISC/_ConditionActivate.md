---
ns: MISC
confidence: rage.tools iter2-medium
---
## _CONDITION_ACTIVATE

```c
// 0xDB9375109C264048
int _CONDITION_ACTIVATE(Any* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CCF5A0",
 "calls": 860,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Struct {hash,data,..,owner}: registers hash in sorted table 149df7a18 and active set 149df7a28, stores owner, returns slot handle. 860 calls as if(!IS_ACTIVE(h)) this({h}). Order Activate<ClearAll(D5FD)<Deactivate.. needs one noun; CONDITION inferred."
}
```
