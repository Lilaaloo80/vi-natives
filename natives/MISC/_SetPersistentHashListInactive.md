---
ns: MISC
aliases: ["_SET_OPTION_TAGS_DISABLED", "_DISABLE_HASH_LIST"]
confidence: rage.tools iter1-medium
---
## _SET_PERSISTENT_HASH_LIST_INACTIVE

```c
// 0x95B2FC8B4221753B
void _SET_PERSISTENT_HASH_LIST_INACTIVE(Hash* p0, int p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04C177B0",
 "calls": 5,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04C177B0/0x04C192A0: flag=0 twin of 0X3A5FF20611E0852E; calls 0x144c192e0(&empty,&span,cat) -> 0x14293f820(DAT_14aae3828,h,cat,0). gamemodes.cs calls on FlowGraph exit/stop w/ property hashes (cat 1) & hash arrays (cat 2); not SET_PED_DECOMPOSED. Fits window."
}
```
