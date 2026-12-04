---
ns: MISC
aliases: ["GET_UTF8_WORD_COUNT"]
confidence: rage.tools estimate low
---
## _GET_TYPED_HASH_KEY_8

```c
// 0x79CCE2275741E1B9
int _GET_TYPED_HASH_KEY_8(const char* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E88090",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: 32-bit typed-hash function, namespace slot 8 (table 1499fed18); native.cs wraps it as a typed-hash constructor. Slot noun unknown; slot-numbered like _GET_TYPED_HASH_KEY_2/_7, sorts before _GET_VEHICLE_FROM_INDEXED_ITEM."
}
```
