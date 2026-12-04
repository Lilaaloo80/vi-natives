---
ns: PED
confidence: rage.tools exe-ghidra-medium
---
## _IS_PED_RUNNING_BEHAVIOUR_OF_TYPE

```c
// 0x5342057DE5A227FD
BOOL _IS_PED_RUNNING_BEHAVIOUR_OF_TYPE(Ped p0, Hash behaviourHash);
```

## Parameters
* **p0**:
* **behaviourHash**:

## Return value

## Research
```json
{
 "rva": "0x04BD17B0",
 "calls": 765,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Same +0x5a1 'running' bit as 0x72CA8A3B6BECD283, then compares the current item definition's hash with the argument; scripts pass hashes such as \"leavedispute\". Sorts before its prefix twin 0x72CA (prefix sorts after)."
}
```
