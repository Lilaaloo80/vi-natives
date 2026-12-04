---
ns: MISC
confidence: rage.tools estimate low
---
## _SYNC_GET_DATA_BLOCK

```c
// 0x6A0BD979BF17687F
BOOL _SYNC_GET_DATA_BLOCK(Hash p0, Hash p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04465560",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: estate def -> local player's estate inventory item (142b22760); returns the int +0x14 of the child keyed by the hash whose type is 'vehicle' (0xDD245B9C), else 142b22a80 scan. Placeholder for order BEST_MATCH<x<BOUNDS"
}
```
