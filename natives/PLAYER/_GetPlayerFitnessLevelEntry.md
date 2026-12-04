---
ns: PLAYER
aliases: ["_GET_PLAYER_CHARACTER_DATA_ENTRY"]
confidence: rage.tools estimate low
---
## _GET_PLAYER_FITNESS_LEVEL_ENTRY

```c
// 0x55413AD8FBD994C2
Any _GET_PLAYER_FITNESS_LEVEL_ENTRY(Hash p0, int p1, int p2, Any* p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Return value

## Research
```json
{
 "rva": "0x04500C70",
 "calls": 88,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "LOW: character record in table 0x149E24FD8, one of 4 lists by track 0..3, entry index (stride 0x18) else default 0x149E24E30, found flag out; gamemodes reads int +12. 'Fitness' noun guessed (weight/date context)."
}
```
