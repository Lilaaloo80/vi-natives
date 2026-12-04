---
ns: PLAYER
aliases: ["IS_PLAYER_IN_CUTSCENE"]
confidence: rage.tools estimate low
---
## _IS_PLAYER_IN_VEHICLE_TASK

```c
// 0x07A98578D6B1A671
BOOL _IS_PLAYER_IN_VEHICLE_TASK(Player p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04503200",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: player ped task tree +0x650: task 0x10 passing a state check, or task 0x9c whose vfunc +0x488 is true. Called after vehicle focus areas, then resets cam heading. Window IS_PLAYER_FREE_FOR_AMBIENT_TASK..IS_PLAYER_PLAYING; task ids guessed."
}
```
