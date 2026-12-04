---
ns: PLAYER
aliases: ["_IS_IN_USE_PLAYER_CHARACTER"]
confidence: rage.tools estimate low
---
## _IS_IN_USE_STORY_CHARACTER

```c
// 0xBEBA30120A24985E
BOOL _IS_IN_USE_STORY_CHARACTER(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04502DA0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: story-character record lookup by hash (shared with _GET_STORY_CHARACTER_TEMPERAMENT_VALUE) returns byte +0x154; story000 asks it of the other protagonist and bails when true. Window forces IsIn[A-Z]/IsInc<l; noun guessed."
}
```
