---
ns: MISC
aliases: ["GET_SCRIPT_INSTANCE_COUNT", "_GET_SCENE_HASH_FROM_STRING"]
confidence: rage.tools iter1-high
---
## _GET_SCRIPT_EVENT_NAME_HASH_KEY

```c
// 0x71824647B793C743
Hash _GET_SCRIPT_EVENT_NAME_HASH_KEY(const char* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E87870",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "0x03E87870->0x143eafa10 hashes string via 32-bit hasher 0x144fc2180 slot 0x17; native.cs:5249/5276/5286 is the ScriptEventNameHashString (0x1AE788F320122A1F, 4-byte) constructor; 3rd of 6 sorted Script*NameHashString hashers in GET_ROOM_KEY..GET_SCRIPT_TIME_*"
}
```
