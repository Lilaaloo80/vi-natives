---
ns: PLAYER
confidence: rage.tools exe-ghidra-medium
---
## _ADD_INTERACTION_OPTION_FLAG

```c
// 0x48226A6B6C29437C
void _ADD_INTERACTION_OPTION_FLAG(int option, Hash flag);
```

## Parameters
* **option**:
* **flag**:

## Research
```json
{
 "rva": "0x044FBF70",
 "calls": 10958,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Resolves a class 0xD5CBB7E8 interaction child, validates the hash (tables 0x148efdaf8/0x148efdb10) and queues it on 0x14a9b3e18+0x6E00; 10958 calls, always on the id returned by 0xA484 before _REGISTER_INTERACTION_ON_TRIGGERED."
}
```
