---
ns: PLAYER
aliases: ["_CLEAR_PLAYER_MANAGER_VALUE", "_CLEAR_PROTAGONIST_RELATIONSHIP_LEVEL_LOWER_BOUND"]
confidence: rage.tools r2-medium
---
## _CLEAR_RELATIONSHIP_VALUE_LOWER_BOUND

```c
// 0x415CCE4D7FD22084
void _CLEAR_RELATIONSHIP_VALUE_LOWER_BOUND();
```

## Research
```json
{
 "rva": "0x044FD800",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "Writes manager 0x14a94b7a8 +0x18c = 0, the floor _SET_RELATIONSHIP_VALUE_LOWER_BOUND sets and _SET_RELATIONSHIP_VALUE clamps to; story000 calls it in the else branch of that setter. Renamed from PROTAGONIST_RELATIONSHIP_LEVEL to share the noun."
}
```
