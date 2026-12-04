---
ns: PED
confidence: rage.tools estimate low
---
## _REACT_TO_PED

```c
// 0xCB94482DD1E29278
void _REACT_TO_PED(Ped p0, Ped p1, BOOL p2, BOOL p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x044C1E60",
 "calls": 46,
 "arg_cells": 6,
 "return_cells": 0,
 "evidence": "LOW: resolves two peds, builds a target descriptor for the second and queues response record 0x17BEF (1500/3000 ms) on the first ped's +0x3b0 list; p3 skips if one is pending; cell 4 unused. Called before TASK_FLEE_PED. Window PLAY_SOUND..REMOVE_BLIP."
}
```
