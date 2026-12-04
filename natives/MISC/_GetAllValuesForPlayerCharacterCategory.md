---
ns: MISC
aliases: ["_GET_ALL_UNLOCKED_HASHES_FOR_PLAYER_CHARACTER"]
confidence: rage.tools estimate low
---
## _GET_ALL_VALUES_FOR_PLAYER_CHARACTER_CATEGORY

```c
// 0x2A61DAEA1893CA35
BOOL _GET_ALL_VALUES_FOR_PLAYER_CHARACTER_CATEGORY(Hash p0, Hash p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x03E84AF0",
 "calls": 4,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: table 14ab569c8 keyed by game mode (14aae3b70, as _GET_CURRENT_GAME_MODE_PLAYER_CHARACTERS), variant, character; copies up to 31 hashes whose category matches; scripts pass Hash(\"player_lucia\"),0x487504D8,&HashString[]. Noun 'values' unproven."
}
```
