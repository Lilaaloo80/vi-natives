---
ns: PLAYER
aliases: ["_RESET_PLAYER_MANAGER_LIMIT", "_CLEAR_PROTAGONIST_RELATIONSHIP_LEVEL_UPPER_BOUND"]
confidence: rage.tools r2-medium
---
## _CLEAR_RELATIONSHIP_VALUE_UPPER_BOUND

```c
// 0x1801667A89FC9FD1
void _CLEAR_RELATIONSHIP_VALUE_UPPER_BOUND();
```

## Research
```json
{
 "rva": "0x044FD840",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "Writes manager 0x14a94b7a8 +0x188 = 100, resetting the ceiling _SET_RELATIONSHIP_VALUE_UPPER_BOUND sets; story000 calls it in that setter's else branch. Renamed from PROTAGONIST_RELATIONSHIP_LEVEL to share the noun; Lower<Upper order holds."
}
```
