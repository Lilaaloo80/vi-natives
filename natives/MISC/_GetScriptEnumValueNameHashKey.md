---
ns: MISC
aliases: ["GET_SCRIPT_ID_FROM_NAME", "_GET_SCENARIO_HASH_FROM_STRING"]
confidence: rage.tools iter1-high
---
## _GET_SCRIPT_ENUM_VALUE_NAME_HASH_KEY

```c
// 0x355B7C1AFF13C265
Hash _GET_SCRIPT_ENUM_VALUE_NAME_HASH_KEY(const char* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E87800",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "0x03E87800->0x143eafa30 hashes string via 32-bit hasher 0x144fc2180 slot 0x18; native.cs:10551/10578/10588 is the ScriptEnumValueNameHashString (0x4E1E868992C2B483, 4-byte) constructor; 2nd of 6 sorted Script*NameHashString hashers in GET_ROOM_KEY..GET_SCRIPT_TIME_*"
}
```
