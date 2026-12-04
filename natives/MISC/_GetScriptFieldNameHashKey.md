---
ns: MISC
aliases: ["GET_SCRIPT_NAME_HASH", "_GET_SCHEMA_HASH_FROM_STRING"]
confidence: rage.tools iter1-high
---
## _GET_SCRIPT_FIELD_NAME_HASH_KEY

```c
// 0xC301F0251E3B2F53
Any _GET_SCRIPT_FIELD_NAME_HASH_KEY(const char* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E878E0",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "0x03E878E0->0x143eaf9f0 hashes string via 64-bit hasher slot 0x0B; native.cs:23479/23516/23526 is the ScriptFieldNameHashString (0xA8D5F6964C483B7E, 8-byte) constructor; 4th of 6 sorted Script*NameHashString hashers in GET_ROOM_KEY..GET_SCRIPT_TIME_*"
}
```
