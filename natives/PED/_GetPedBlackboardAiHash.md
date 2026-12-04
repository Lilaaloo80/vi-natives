---
ns: PED
confidence: rage.tools exe-ghidra-medium
---
## _GET_PED_BLACKBOARD_AI_HASH

```c
// 0xE8C86614412E22BD
Hash _GET_PED_BLACKBOARD_AI_HASH(Ped p0, Hash key);
```

## Parameters
* **p0**:
* **key**:

## Return value

## Research
```json
{
 "rva": "0x04BCBB30",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "ped blackboard FUN_144e6ea40/9f0, hash reader FUN_14013fb30 (shared with _GET_PED_BLACKBOARD_HASH/_SCRIPT_HASH) with a different scope; script compares key 0x4B589F67 with 'intimidationonass' beside _GET_PED_BLACKBOARD_INT"
}
```
