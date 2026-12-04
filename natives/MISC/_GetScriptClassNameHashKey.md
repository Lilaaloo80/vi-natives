---
ns: MISC
aliases: ["GET_SCRIPT_HASH_FROM_NAME", "_GET_SCALEFORM_HASH_FROM_STRING"]
confidence: rage.tools iter1-high
---
## _GET_SCRIPT_CLASS_NAME_HASH_KEY

```c
// 0x57DDE4CA53308CAD
Any _GET_SCRIPT_CLASS_NAME_HASH_KEY(const char* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E877A0",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "0x03E877A0->0x143eafa50 hashes string via 64-bit hasher slot 10 (0x0A); native.cs:28453/28490/28500 is the ScriptClassNameHashString (0xDD5BF7E05CD4710B, 8-byte) constructor; first of 6 alphabetically sorted Script*NameHashString hashers in 0x03E877A0..0x03E879B0"
}
```
