---
ns: SCRIPT
aliases: ["_UNREGISTER_TRACKED_KEY", "_UNREGISTER_TRACKED_ID_PAIR"]
confidence: rage.tools iter2-medium
---
## _UNREGISTER_TRACKED_CALLBACK

```c
// 0x3DF5AF260BEF017B
void _UNREGISTER_TRACKED_CALLBACK(int p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x0450A9A0",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "swap-removes the 0x18-byte entry of table 147bc4e38 whose +0/+4 equal (id, key), the pair 0x1B4F registers, also pruning dead entries; shared.cs calls it after removing the key from its set when 0x9552 is false"
}
```
