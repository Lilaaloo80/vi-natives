---
ns: PLAYER
confidence: rage.tools exe-ghidra-medium
---
## _REQUEST_INTERACTION_GROUP_REMOVE_OPTION

```c
// 0x3F46B351D9994B21
void _REQUEST_INTERACTION_GROUP_REMOVE_OPTION(int group, Hash option);
```

## Parameters
* **group**:
* **option**:

## Research
```json
{
 "rva": "0x04505820",
 "calls": 33,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "FUN_144513150 walks the group's child interactions (+0xFC/+0x100) and detaches the one whose +0x24 equals the hash; scripts call it before _UNREGISTER_STANDALONE_INTERACTION and re-adding the option."
}
```
