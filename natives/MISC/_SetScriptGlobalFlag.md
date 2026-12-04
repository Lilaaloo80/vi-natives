---
ns: MISC
confidence: rage.tools iter1-medium
---
## _SET_SCRIPT_GLOBAL_FLAG

```c
// 0xB4856771BA4C94BC
void _SET_SCRIPT_GLOBAL_FLAG(int p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A91170",
 "calls": 67,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x04A91170 (2/0): sets/clears bit flagIndex in global bitset 0x14a922eb0 (adjacent to 0x14a922eb8 _SET_SCRIPT_HASH_PAIR_FLAG). 67 calls in gamemodes/story000/shared pass small bit indices (0,16,17,29) beside ACTIVATE_GOAL_CONTEXT; not SET_SUPER_JUMP_THIS_FRAME."
}
```
