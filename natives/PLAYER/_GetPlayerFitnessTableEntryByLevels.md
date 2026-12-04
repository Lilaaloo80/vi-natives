---
ns: PLAYER
aliases: ["_GET_PLAYER_CHARACTER_DATA_TIMED_ENTRY"]
confidence: rage.tools estimate low
---
## _GET_PLAYER_FITNESS_TABLE_ENTRY_BY_LEVELS

```c
// 0x2F989D7004B07C3F
Any _GET_PLAYER_FITNESS_TABLE_ENTRY_BY_LEVELS(Hash p0, int p1, int p2, Any* p3);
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
 "rva": "0x04500DF0",
 "calls": 14,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "LOW: same +0x5C/+0x60 list of the 0x149E24FD8 record, matched on the int pair +0x10/+0x14; gamemodes calls it after _STAT_HUMAN_ATTRIBUTE_CHANGED('weight') and writes int +12 with _SET_CHARACTER_STAT_VALUE."
}
```
