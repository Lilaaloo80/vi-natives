---
ns: MISC
confidence: rage.tools iter2-medium
---
## _CONDITION_DEACTIVATE

```c
// 0x622C67FF3C2BDB16
BOOL _CONDITION_DEACTIVATE(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CCF6A0",
 "calls": 440,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Looks the hash up in active set 149df7a28 and releases its slot chain in 149df79f8 (same release helper 1416a7860 as B829); returns found. 440 calls paired with _CONDITION_ACTIVATE/_CONDITION_IS_ACTIVE on the same literal hashes."
}
```
