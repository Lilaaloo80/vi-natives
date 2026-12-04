---
ns: PLAYER
confidence: rage.tools exe-ghidra-medium
---
## _IS_STORY_CHARACTER_UNLOCKED

```c
// 0xCEB79E5C9BB2370A
BOOL _IS_STORY_CHARACTER_UNLOCKED(int player);
```

## Parameters
* **player**:

## Return value

## Research
```json
{
 "rva": "0x04503BE0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "FUN_144515460 returns byte +0x14c of the player-manager character record (same lookup as the TEMPERAMENT getters beside it), the byte 0x7EC277E8 sets; story000 calls 0x7EC2(partner,1) then returns early if this is false."
}
```
