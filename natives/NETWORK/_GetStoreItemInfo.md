---
ns: NETWORK
confidence: rage.tools estimate low
---
## _GET_STORE_ITEM_INFO

```c
// 0x30B2B1F2CA2DFA11
BOOL _GET_STORE_ITEM_INFO(int p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04C13C60",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: looks the id up in online manager 0x14aad5e08 (lock 0x1498f84e0), fills four strings plus -1 float defaults and copies them to the script struct; returns found. gamemodes skips entries when false. Sorts before _GET_STORED_ENTITIES_OF_ENTITY."
}
```
