---
ns: SCRIPT
aliases: ["_SET_TRACKED_SCRIPT_HASH"]
confidence: rage.tools iter1-medium
---
## _SET_TARGET_SCRIPT_HASH

```c
// 0x05FF605F3F8037EC
void _SET_TARGET_SCRIPT_HASH(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04A91500",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "0x04A91500 (1/0): stores 32-bit hash in global 0x147bd67cc (adjacent to 0x147bd67d0 hash map used by _SET_SCRIPT_HASH_STATE), not const char* SET_SCRIPT_AS_NO_LONGER_NEEDED. Called with (uint)local_1.f_18 in story000.func_073E2B; sits just before SET_TAXI_LIGHTS."
}
```
