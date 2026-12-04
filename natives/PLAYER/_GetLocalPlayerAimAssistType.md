---
ns: PLAYER
aliases: ["GET_IS_USING_ALTERNATE_HANDBRAKE"]
confidence: rage.tools estimate low
---
## _GET_LOCAL_PLAYER_AIM_ASSIST_TYPE

```c
// 0x9914C97A3B571487
int _GET_LOCAL_PLAYER_AIM_ASSIST_TYPE();
```

## Return value

## Research
```json
{
 "rva": "0x044FFAA0",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: returns int +0x8 of the settings record behind 0x149E25720, whose +0x0 is _GET_LOCAL_PLAYER_AIM_ASSIST_MODE; shared.cs packs it with both aim-state natives into one record. Sorts AimAssistMode < x < AimState."
}
```
