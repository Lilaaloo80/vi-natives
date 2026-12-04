---
ns: MISC
aliases: ["GET_LOCALIZED_STRING_FROM_LABEL"]
confidence: rage.tools estimate low
---
## _GET_LEGACY_STRING_HASH

```c
// 0xB328887994A50698
Any _GET_LEGACY_STRING_HASH(const char* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E865E0",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: script string -> GET_HASH_KEY-family 64-bit hasher with namespace 0; 32-bit sibling _GET_LEGACY_STRING_ID follows. Only native.cs wrappers (non-empty else 0L). Noun is a placeholder fitted to GET_KEY_FOR_ENTITY_IN_ROOM..GET_LENGTH_OF_LITERAL_STRING."
}
```
