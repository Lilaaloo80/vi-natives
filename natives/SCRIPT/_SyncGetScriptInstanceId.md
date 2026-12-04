---
ns: SCRIPT
aliases: ["_SYNC_LOAD_PENDING"]
confidence: rage.tools estimate low
---
## _SYNC_GET_SCRIPT_INSTANCE_ID

```c
// 0x573D03D9781CE434
BOOL _SYNC_GET_SCRIPT_INSTANCE_ID(Any* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04465870",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: current script thread context (144f61e80/144f61f30): out = +0x2e8 when +0x2e0 == 0, returns that test. Callers hash it with GET_HASH_OF_THIS_SCRIPT_NAME and the type handle into an identity, zeroing on false"
}
```
