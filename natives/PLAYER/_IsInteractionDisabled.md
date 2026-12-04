---
ns: PLAYER
confidence: rage.tools exe-ghidra-medium
---
## _IS_INTERACTION_DISABLED

```c
// 0x8BA5CC8DCA89ED52
BOOL _IS_INTERACTION_DISABLED(int interaction);
```

## Parameters
* **interaction**:

## Return value

## Research
```json
{
 "rva": "0x04502E80",
 "calls": 302,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "resolves an interaction handle (class 0xD5CBB7E8) and returns state +0x78 != 1, false for a bad handle; scripts call 0x1E21 when it is true inside a volume and 0xE269 when false outside, an enable/disable pair; 300 call sites"
}
```
