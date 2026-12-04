---
ns: MISC
aliases: ["GET_CHARACTER_TYPE_FROM_NAME"]
confidence: rage.tools estimate low
---
## _GET_ARBITRARY_STRING_HASH

```c
// 0xE6F5EF355D60987E
Any _GET_ARBITRARY_STRING_HASH(const char* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E84C20",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: no lock; returns the 64-bit Murmur3-style hash (0x87c37b91114253d5/0x4cf5ad432745937f) of the script string through the engine string-hash hook. Only native.cs wrappers (non-empty string else 0). Noun is a placeholder fitted to GET_ANGLE..GET_COORDS."
}
```
