---
ns: MISC
aliases: ["GET_NUM_CHARACTERS_IN_STRING"]
confidence: rage.tools estimate low
---
## _GET_NONFINAL_HASH_FROM_STRING

```c
// 0xB89BD7319094ADD8
Any _GET_NONFINAL_HASH_FROM_STRING(const char* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E86860",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: script string -> GET_HASH_KEY-family 64-bit hasher with namespace 1. Only native.cs wrappers building a hash value from a non-empty string (else 0L). Noun is a placeholder fitted after GET_NEXT_WEATHER_TYPE_HASH_NAME."
}
```
