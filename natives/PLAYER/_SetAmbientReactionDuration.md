---
ns: PLAYER
aliases: ["_SET_AMBIENT_ATTENTION_TIMEOUT_FOR_PED", "_SET_COMBAT_ALERT_DURATION"]
confidence: rage.tools estimate low
---
## _SET_AMBIENT_REACTION_DURATION

```c
// 0xFB6FD02E5B5417ED
void _SET_AMBIENT_REACTION_DURATION(Ped p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04506020",
 "calls": 9,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: player-info comp 0x33: timer +0x313c = seconds*1000 from now (+0x3140) unless a longer one runs, clears +0x3156; story000 sets 15.0 on PLAYER_PED_ID. Renamed to sort _SET_AMBIENT_POPULATION_OVERRIDE < x < _SET_AMBIENT_SPAWN_*."
}
```
