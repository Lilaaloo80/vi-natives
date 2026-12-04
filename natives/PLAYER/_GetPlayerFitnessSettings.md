---
ns: PLAYER
aliases: ["_GET_PLAYER_CHARACTER_DATA_STATE"]
confidence: rage.tools estimate low
---
## _GET_PLAYER_FITNESS_SETTINGS

```c
// 0xA55825FFCF7E16EF
Any _GET_PLAYER_FITNESS_SETTINGS(Any* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04500D40",
 "calls": 19,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: returns the 0x149E24FD8 data object itself (else default 0x149E24E48) with a found flag; gamemodes copies 36 bytes beside GET_CLOCK_* reads, in code that uses 0x5541. Noun guessed."
}
```
