---
ns: NETWORK
confidence: rage.tools iter2-stub
---
## _IS_REPLICATED_OBJECT_LOCAL

```c
// 0x92C37C7C312577E2
BOOL _IS_REPLICATED_OBJECT_LOCAL(Any p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04C14390",
 "calls": 20,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Stub: always returns 1, argument unused; shops checks !0x217B || !0x92C3 || 0x3B22==0 on the same replicated object before writing. Sorts IsPropStorageBusy..IsReplicatedObjectRegistered."
}
```
