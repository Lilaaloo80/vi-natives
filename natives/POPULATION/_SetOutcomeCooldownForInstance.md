---
ns: POPULATION
aliases: ["_SET_OFF_LIMITS_AREA_RECORD"]
confidence: rage.tools estimate low
---
## _SET_OUTCOME_COOLDOWN_FOR_INSTANCE

```c
// 0x23B6603D00ED49EC
void _SET_OUTCOME_COOLDOWN_FOR_INSTANCE(Any* p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04506E30",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: struct {guid, area, int}: finds the scene/instance entry (lookup shared with _START_PLAYER_SWITCH_SCENE), reads the outcome-14 duration and stores an expiry in timed map 0x149e25708; called right after 0xC38B. Sorts after it."
}
```
