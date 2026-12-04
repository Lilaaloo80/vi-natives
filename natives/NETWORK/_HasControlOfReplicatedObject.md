---
ns: NETWORK
confidence: rage.tools iter2-stub
---
## _HAS_CONTROL_OF_REPLICATED_OBJECT

```c
// 0x3B2296A3689A826F
BOOL _HAS_CONTROL_OF_REPLICATED_OBJECT(Any p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04C13E90",
 "calls": 20,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Stub: always returns 1, argument unused; scripts test it with 0x217B and 0x92C3 on the same replicated object before replication_barrier writes. Sorts before HAS_OBJECT_BEEN_BROKEN."
}
```
