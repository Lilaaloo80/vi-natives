---
ns: MISC
aliases: ["_GET_PICKUP_HASH_ENABLED"]
confidence: rage.tools iter2-medium
---
## _GET_PERSISTENT_HASH_ACTIVE

```c
// 0x8E1A2837A38068D9
BOOL _GET_PERSISTENT_HASH_ACTIVE(Hash p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04C13AC0",
 "calls": 4,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Looks the hash up in map 0x14aae3828 (0x90-byte groups), true when entry +5 == category and bit0 of +4 set (bit7 clear); the same map _SET_PERSISTENT_HASH_LIST_ACTIVE/INACTIVE write per category. gamemodes gates with (id,1)."
}
```
