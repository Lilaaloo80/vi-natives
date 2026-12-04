---
ns: MISC
aliases: ["GET_UTF8_STRING_LENGTH"]
confidence: rage.tools estimate low
---
## _GET_TYPED_HASH_KEY_7

```c
// 0x7BE95D5FB0856A94
int _GET_TYPED_HASH_KEY_7(const char* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E88020",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: 32-bit typed-hash function, namespace slot 7 (table 1499fed18); native.cs wraps it as a typed-hash constructor. Slot noun unknown, so the slot-numbered form of sibling _GET_TYPED_HASH_KEY_2 (64-bit slot 2) is kept."
}
```
