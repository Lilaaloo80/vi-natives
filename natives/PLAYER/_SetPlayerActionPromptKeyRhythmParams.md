---
ns: PLAYER
confidence: rage.tools estimate low
---
## _SET_PLAYER_ACTION_PROMPT_KEY_RHYTHM_PARAMS

```c
// 0x8858FA4DABAF01CF
void _SET_PLAYER_ACTION_PROMPT_KEY_RHYTHM_PARAMS(int p0, int p1, float p2, float p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x04507700",
 "calls": 7,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "LOW: requests input mode 0x24347ECF and queues command 0x146625c30 {int,float,float}; callers pass (6,0.5,0) and (40,1.4,15.0) right after 0x9716. Sibling of KEY_COUNT/KEY_MASH; rhythm reading guessed"
}
```
