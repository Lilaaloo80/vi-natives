---
ns: MISC
aliases: ["GET_SCRIPT_RUNNING_COUNT", "_GET_SCRIPT_HASH_FROM_STRING"]
confidence: rage.tools iter1-high
---
## _GET_SCRIPT_METHOD_NAME_HASH_KEY

```c
// 0x32B7558ED047F5E5
Hash _GET_SCRIPT_METHOD_NAME_HASH_KEY(const char* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E87940",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "0x03E87940->0x143eaf9d0 hashes string via 32-bit hasher 0x144fc2180 slot 0x14; native.cs:8881/8908/8918 is the ScriptMethodNameHashString (0x3E67B825B24BBD0C, 4-byte) constructor; 5th of 6 sorted Script*NameHashString hashers in GET_ROOM_KEY..GET_SCRIPT_TIME_*"
}
```
