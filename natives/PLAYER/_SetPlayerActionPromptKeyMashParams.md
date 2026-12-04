---
ns: PLAYER
confidence: rage.tools estimate low
---
## _SET_PLAYER_ACTION_PROMPT_KEY_MASH_PARAMS

```c
// 0xD5BE0FA996E3E704
void _SET_PLAYER_ACTION_PROMPT_KEY_MASH_PARAMS(int p0, int p1, float p2, float p3, int p4, float p5);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:
* **p5**:

## Research
```json
{
 "rva": "0x04507690",
 "calls": 3,
 "arg_cells": 6,
 "return_cells": 0,
 "evidence": "LOW: requests input mode 0x787059CB and queues command 0x146625c30 with five values; callers pass (20,3.0,5.0,700,0), (13,1.0,1.3,800,0), (35,3.0,6.0,1000,0.5): a press-count mash. Field roles guessed"
}
```
